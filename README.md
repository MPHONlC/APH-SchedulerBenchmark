<div align="center">

# APH Scheduler Benchmark

*Runs the same work through LibAsync and the LibAPH scheduler, alone and together, during a loading screen, at login and while you play, and shows what each did to your fps.*

![Version](https://img.shields.io/badge/version-2026.12.08.22.04-9CD04C?style=flat-square)
![ESO API](https://img.shields.io/badge/ESO%20API-101051%20%7C%20101052-00FFFF?style=flat-square)
![License](https://img.shields.io/badge/license-All%20Rights%20Reserved-fa9c1b?style=flat-square)
![Platform](https://img.shields.io/badge/platform-PC-FF69B4?style=flat-square)

</div>

## Dependencies

Requires **[LibAPH](https://www.esoui.com/downloads/info4917-LibAPH.html)** (shared helper library, hard dependency).

Compatible with:
- **[LibAsync](https://www.esoui.com/downloads/info2125-LibAsync.html):** needed for the LibAsync and Both columns. Without it only the game alone and LibAPH run.

## Before you test

1. Open the Add-Ons menu and turn off every add-on except LibAPH, LibAsync and APH Scheduler Benchmark.
2. Reload or log in again, then stand somewhere quiet, away from other players.
3. Type `/schedbench`. The Tests page says in green that nothing else is running, or names what still is.

## Tests

- **UI load:** every simulated add-on queues its work while the UI loads, so the work runs next to the loading screen. One reload per run.
- **Add-on load:** every simulated add-on queues its work the moment the loading screen ends, like add-ons that build their data at login. One reload per run.
- **Runtime:** while you play, one simulated add-on asks for a short job every half second for 20 seconds. No reload.

Each test runs four times: with no work (the game alone), through LibAsync, through LibAPH's scheduler, and through both at once (half the add-ons on each). Pick 1, 3 or 5 runs of each; the Summary shows the median. The window closes itself while a run records, and a run cut short by a logout or crash can be resumed.

## What it records

- How long the loading screen took, and how much work was done before it ended (UI load).
- When each library's share of the work finished.
- Average fps, 1% low fps, the worst frame and frames under 30 fps while the work ran, and the average fps once it was done.
- Runtime: how long a job waited before it finished, median and longest, for each library.
- Lua time per item, so a slower PC doesn't read as a slower library.

## Pages

- **Tests:** the three tests, runs per library, progress, Stop, Resume and Clear results.
- **Summary:** one table per test, a column for each library, and a line comparing LibAsync with LibAPH. Back to the top sits at the end.
- **Timeline:** one run at a time. Frame time on top with 60 and 30 fps lines, the items each library ran in every frame below, and marks for when work was queued, when the loading screen ended and when each library finished. Hover for one slice.
  - Tabs along the top: Race (how much of each library's work is done), Cost (what each library's items took of the slowest frames), Mirror (LibAsync's items up, LibAPH's down) and Compare (this test's runs side by side).
  - The arrows beside the run name step through the runs. The mouse wheel zooms in at the pointer, down to 20 frames; drag to move a zoomed timeline.
- **Under the compass:** while a plan runs, a line names the test, the run and the requests or jobs left, and says when the UI is about to reload for the next run.
- **With a controller:** set **Control APH Scheduler Benchmark with a controller** under Controls. Then A picks, the D-pad scrolls and steps through runs (up and down switch the timeline tab), LB and RB switch pages, the triggers zoom the timeline, Y opens the right-click menu, the right stick moves the window and the left stick resizes it, and B goes back or closes.
- **Right-click** anywhere on the window: switch pages, pick the timeline tab and the run to show, step to the previous or next run, zoom in or out, show the whole run, delete all runs (asks first) or close.

## Slash Commands

- `/schedbench`: shows or hides the window.
- `/schedbench ui`, `/schedbench addon`, `/schedbench runtime`: starts that test.
- `/schedbench all`: starts all three tests.
- `/schedbench stop`: stops the plan and keeps the runs that finished.
- `/schedbench resume`: carries on after a plan was cut short.
- `/schedbench help`: prints the command list in chat.
- `/schedbenchbug`: opens the bug report copy box.

## License

Copyright © 2026 @APHONlC. All rights reserved. See LICENSE.md

> [!NOTE]
> This add-on is not created by, affiliated with, or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.

For permissions or inquiries, contact @APHONlC on ESOUI.

## Credits

I would like to thank the following, for providing resources and their awesome projects:

- [ESOUI Wiki](https://wiki.esoui.com/Main_Page)
- [@sirinsidiator](https://github.com/esoui/esoui)
- [LibAsync](https://www.esoui.com/downloads/info2125-LibAsync.html)

**Testers & Suggestions:**

<!-- TESTERS:START -->
- @Drakius192
<!-- TESTERS:END -->

**Check out my other addons/projects:**

- [Auto Lua Memory Cleaner](https://www.esoui.com/downloads/fileinfo.php?id=4388#info)
- [Permanent Memento](https://www.esoui.com/downloads/fileinfo.php?id=4116#info)
- [Tamriel Trade Center, HarvestMap, ESO-Hub, ESOUI Auto-Updater](https://www.esoui.com/downloads/fileinfo.php?id=3249#info) <sub>*(Linux, macOS, SteamDeck, & Windows)*</sub>
- [APH Search](https://www.esoui.com/downloads/fileinfo.php?id=4965#info)
- [APH-On Manager](https://www.esoui.com/downloads/fileinfo.php?id=4964#info)
- [APH Profiler](https://www.esoui.com/downloads/fileinfo.php?id=4963#info)
- [APH FPS Graph](https://www.esoui.com/downloads/fileinfo.php?id=4962#info)
- [APH CodeRunner](https://www.esoui.com/downloads/fileinfo.php?id=4961#info)
- [Character Bound Item Hider](https://www.esoui.com/downloads/fileinfo.php?id=4922#info)
- [One APH a Time](https://www.esoui.com/downloads/fileinfo.php?id=4923#info)
- [ALC Benchmark](https://www.esoui.com/downloads/fileinfo.php?id=4960#info)
- [LibAPH](https://www.esoui.com/downloads/fileinfo.php?id=4917#info)

If you like the addon and are considering donating, here's a link. Thank you!

[![Buy Me A Coffee](https://img.shields.io/badge/Support-Buy%20Me%20A%20Coffee-FFDD00?style=flat&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/aph0nlc)

### Bug Reports

If you encounter any issues, please submit a report [here](https://www.esoui.com/portal.php?id=360&a=listbugs)

For feature requests, please submit them [here](https://www.esoui.com/portal.php?id=360&a=listfeatures)
