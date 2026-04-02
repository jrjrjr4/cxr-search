# CXR-Search

## Project Goal

Search large public chest X-ray datasets to find images containing specific combinations of medical devices/hardware. The primary use case is finding CXR images that contain **all** of the following on a single film:

1. **Pacemaker** (highest priority)
2. **NG tube** (nasogastric tube) (highest priority)
3. **Sternal wires** (median sternotomy wires) (highest priority)
4. **Retained surgical needle** (nice-to-have, very rare finding)

We want to identify individual images (not just studies) where multiple devices co-occur, then download/display those images for review.

## Primary Dataset: PadChest

PadChest is the best dataset for this project because it has **structured labels** in a CSV (not just free text reports), making filtering trivial.

- **Source**: http://bimcv.cipf.es/bimcv-projects/padchest/
- **Size**: ~160,000 images from ~67,000 patients
- **Labels**: 174 radiographic findings + 19 differential diagnoses + 104 anatomic locations
- **Label format**: Multi-label per image, stored in a CSV file with a `Labels` column containing semicolon-separated label strings
- **Images**: High-resolution 16-bit PNGs
- **GitHub reference for CSV structure**: https://github.com/auriml/Rx-thorax-automatic-captioning
- **Kaggle sample** (small subset, good for testing): https://www.kaggle.com/datasets/raddar/padchest-chest-xrays-sample

### PadChest Label Mapping

The labels we care about may appear as (check the actual CSV for exact strings, these are approximate):

| Target Finding | Likely PadChest Label(s) |
|---|---|
| Pacemaker | `pacemaker`, `electrical device` |
| NG tube | `NSG tube`, `nasogastric tube` |
| Sternal wires | `sternotomy`, `surgery`, `post-surgical changes` |
| Retained needle | Unlikely to exist as a label (extremely rare finding) |

**Important**: Label strings in PadChest may vary. Always inspect the actual unique label values in the CSV before building filters. Run something like:

```python
import pandas as pd
df = pd.read_csv('PADCHEST_chest_x_ray_images_labels.csv', low_memory=False)
# Explode all labels to see every unique value
all_labels = df['Labels'].dropna().str.split(';').explode().str.strip().unique()
# Then search for keywords
[l for l in sorted(all_labels) if any(k in l.lower() for k in ['pacem', 'nsg', 'nasogast', 'sternotom', 'surgery', 'sternal', 'wire', 'needle', 'electrical', 'device'])]
```

### PadChest CSV Key Columns

- `ImageID`: filename of the image (PNG)
- `Labels`: semicolon-separated list of radiographic findings
- `LabelsLocalizationsBySentence`: labels with anatomical locations per sentence
- `Projection`: PA, AP, lateral, etc. (prefer PA or AP for frontal views)
- `Report`: original radiology report text (in Spanish)
- `PatientID`, `StudyID`: for grouping

## Secondary Dataset: MIMIC-CXR (backup)

If PadChest doesn't yield good results, MIMIC-CXR has 227,835 studies with free-text English radiology reports. Searching requires text matching on report content rather than structured labels.

- **Source**: https://physionet.org/content/mimic-cxr/2.1.0/
- **Access**: Requires PhysioNet credentialing (CITI training + DUA)
- **Reports**: Free text, searchable with regex for co-occurring device mentions
- **JPG version**: https://physionet.org/content/mimic-cxr-jpg/2.1.0/

## Tertiary: Hopkins RFOs Bench (retained needle only)

- 144 CXR images of critical retained foreign objects (needles, sponges, wires)
- GitHub: https://github.com/YuliWanghust/RFO_Bench
- Only useful for the "retained needle" target

## Workflow

### Phase 1: Get and explore the PadChest metadata CSV

1. Download the PadChest CSV (metadata only, not the full 1TB image set)
2. Load into pandas
3. Explore unique label values, find exact label strings for our target devices
4. Report label counts for each target device

### Phase 2: Filter for co-occurring devices

1. Filter for images where Labels contain ALL target devices (pacemaker AND NG tube AND sternal wires)
2. Also generate subsets: any 2 of 3 combinations, in case the triple co-occurrence is rare
3. Prefer frontal projections (PA or AP)
4. Output a filtered CSV with matching image IDs, labels, and any other useful metadata

### Phase 3: Retrieve sample images

1. For the top matches, download the actual image files (from PadChest or Kaggle sample)
2. Display them for visual confirmation that the devices are actually present
3. Save confirmed matches to a `results/` directory

## Technical Notes

- Use Python 3 with pandas, requests, and Pillow/matplotlib for image display
- The PadChest CSV is large but fits in memory (a few hundred MB)
- The Kaggle sample dataset is much smaller and good for testing the pipeline before scaling
- Images are 16-bit PNGs; for display, normalize to 8-bit
- Keep the code modular: separate scripts for metadata exploration, filtering, and image retrieval
- Store config (label mappings, search criteria) in a simple YAML or dict at the top of the main script so it's easy to adjust search terms

## File Structure

```
CXR-Search/
├── CLAUDE.md
├── data/
│   ├── padchest_metadata.csv      # PadChest CSV (downloaded)
│   └── sample_images/             # Small set of test images
├── src/
│   ├── explore_labels.py          # Phase 1: label exploration
│   ├── filter_devices.py          # Phase 2: multi-device filtering
│   └── fetch_images.py            # Phase 3: image retrieval and display
├── results/
│   ├── filtered_matches.csv       # Output: matching image metadata
│   └── images/                    # Output: downloaded matching images
└── requirements.txt
```

## Constraints

- Only use openly licensed / research-use datasets
- Do not redistribute full datasets; only store locally what's needed
- PadChest requires a research use request at the BIMCV site
- For initial development, use the Kaggle sample subset to test the pipeline
