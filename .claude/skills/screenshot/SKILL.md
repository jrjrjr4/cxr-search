---
name: ss
aliases: ["screenshot"]
description: Check recent screenshots from Windows. Use when the user mentions screenshots, asks you to look at something on screen, or references visual content.
allowed-tools: Bash(ls *), Glob(**), Read(**)
---

# NOTE: Screenshot folder path
# The default path below assumes Windows with screenshots at the standard location.
# If your screenshots are stored elsewhere, update SCREENSHOTS_DIR below.
# Common locations:
#   - C:\Users\<YourUsername>\Pictures\Screenshots\
#   - C:\Users\<YourUsername>\OneDrive\Pictures\Screenshots\

Screenshots are at: `C:\Users\Jason\Pictures\Screenshots\`

The user may pass a number as an argument (e.g. `/ss 5`). If provided, use that number as N. If no argument, default N to 3.

1. Use `ls -lt` to find the N most recent .png files in the screenshots folder
2. Read all N screenshots immediately (in parallel if possible)
3. Describe what you see in each one

Do NOT ask the user which screenshots to look at. Always automatically read them.

**IMPORTANT**: If the screenshots folder path above doesn't exist on your machine, ask the user where their screenshots are saved and update this file accordingly.
