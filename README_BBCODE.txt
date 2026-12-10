[SIZE="5"][COLOR="SeaGreen"]APH Scheduler Benchmark[/COLOR][/SIZE]
[COLOR="Gray"][i]Runs the same work through LibAsync and the LibAPH scheduler, alone and together, and shows what each did to your fps.[/i][/COLOR]

[SIZE="3"][COLOR="DarkOrchid"]Dependencies:[/COLOR][/SIZE]

This addon requires:
[LIST]
[*] [url="https://www.esoui.com/downloads/info4917-LibAPH.html"][COLOR="#FF69B4"]LibAPH[/COLOR][/url] [COLOR="Gray"][i](Required Unified helpers shared with my addons)[/i][/COLOR]
[/LIST]
[url="https://www.esoui.com/downloads/info2125-LibAsync.html"][COLOR="#FF69B4"]LibAsync[/COLOR][/url] is optional. Without it only the game alone and LibAPH run.

[SIZE="3"][COLOR="DarkOrchid"]Before you test[/COLOR][/SIZE]

[LIST=1]
[*] Open the Add-Ons menu and turn off every add-on except LibAPH, LibAsync and APH Scheduler Benchmark.
[*] Reload or log in again, then stand somewhere quiet, away from other players.
[*] Type [color=#00FFFF]/schedbench[/color]. The Tests page says in green that nothing else is running, or names what still is.
[/LIST]

[SIZE="3"][COLOR="DarkOrchid"]Tests[/COLOR][/SIZE]

[LIST]
[*] [b]UI load:[/b] every simulated add-on queues its work while the UI loads, so the work runs next to the loading screen. One reload per run.
[*] [b]Add-on load:[/b] every simulated add-on queues its work the moment the loading screen ends, like add-ons that build their data at login. One reload per run.
[*] [b]Runtime:[/b] while you play, one simulated add-on asks for a short job every half second for 20 seconds. No reload.
[/LIST]
Each test runs four times: with no work [COLOR="Gray"][i](the game alone)[/i][/COLOR], through LibAsync, through LibAPH's scheduler, and through both at once [COLOR="Gray"][i](half the add-ons on each)[/i][/COLOR]. Pick 1, 3 or 5 runs of each; the Summary shows the median. The window closes itself while a run records, and a run cut short by a logout or crash can be resumed.

[SIZE="3"][COLOR="DarkOrchid"]What it records[/COLOR][/SIZE]

[LIST]
[*] How long the loading screen took, and how much work was done before it ended [COLOR="Gray"][i](UI load)[/i][/COLOR]
[*] When each library's share of the work finished.
[*] Average fps, 1% low fps, the worst frame and frames under 30 fps while the work ran, and the average fps once it was done.
[*] Runtime: how long a job waited before it finished, median and longest, for each library.
[*] Lua time per item, so a slower PC doesn't read as a slower library.
[/LIST]

[SIZE="3"][COLOR="DarkOrchid"]Pages[/COLOR][/SIZE]

[LIST]
[*] [b]Tests:[/b] the three tests, runs per library, progress, Stop, Resume and Clear results.
[*] [b]Summary:[/b] one table per test, a column for each library, and a line comparing LibAsync with LibAPH. Back to the top sits at the end.
[*] [b]Timeline:[/b] one run at a time. Frame time on top with 60 and 30 fps lines, the items each library ran in every frame below, and marks for when work was queued, when the loading screen ended and when each library finished. Hover for one slice.
[list]
[*] Tabs along the top: Race [COLOR="Gray"][i](how much of each library's work is done)[/i][/COLOR], Cost [COLOR="Gray"][i](what each library's items took of the slowest frames)[/i][/COLOR], Mirror [COLOR="Gray"][i](LibAsync's items up, LibAPH's down)[/i][/COLOR] and Compare [COLOR="Gray"][i](this test's runs side by side)[/i][/COLOR].
[*] The arrows beside the run name step through the runs. The mouse wheel zooms in at the pointer, down to 20 frames; drag to move a zoomed timeline.
[/list]
[*] [b]Under the compass:[/b] while a plan runs, a line names the test, the run and the requests or jobs left, and says when the UI is about to reload for the next run.
[*] [b]With a controller:[/b] set [b]Control APH Scheduler Benchmark with a controller[/b] under Controls. Then A picks, the D-pad scrolls and steps through runs [COLOR="Gray"][i](up and down switch the timeline tab)[/i][/COLOR], LB and RB switch pages, the triggers zoom the timeline, Y opens the right-click menu, the right stick moves the window and the left stick resizes it, and B goes back or closes.
[*] [b]Right-click[/b] anywhere on the window: switch pages, pick the timeline tab and the run to show, step to the previous or next run, zoom in or out, show the whole run, delete all runs [COLOR="Gray"][i](asks first)[/i][/COLOR] or close.
[/LIST]

[SIZE="3"][COLOR="DarkOrchid"]Slash Commands[/COLOR][/SIZE]

[LIST]
[*] [color=#00FFFF]/schedbench[/color]: shows or hides the window.
[*] [color=#00FFFF]/schedbench ui[/color], [color=#00FFFF]/schedbench addon[/color], [color=#00FFFF]/schedbench runtime[/color]: starts that test.
[*] [color=#00FFFF]/schedbench all[/color]: starts all three tests.
[*] [color=#00FFFF]/schedbench stop[/color]: stops the plan and keeps the runs that finished.
[*] [color=#00FFFF]/schedbench resume[/color]: carries on after a plan was cut short.
[*] [color=#00FFFF]/schedbench help[/color]: prints the command list in chat.
[*] [color=#00FFFF]/schedbenchbug[/color]: opens the bug report copy box.
[/LIST]

[center]
[SIZE="5"][COLOR="Red"]LICENSE & USAGE[/COLOR][/SIZE]

Copyright © 2026 [COLOR="#FF69B4"]@APHONlC[/COLOR]. All rights reserved. See LICENSE.md

[COLOR="Gray"][i](For permissions or inquiries, contact [COLOR="#FF69B4"]@APHONlC[/COLOR] on ESOUI.)[/i][/COLOR]

[SIZE="5"][COLOR="Red"]Credits[/COLOR][/SIZE]
[b][COLOR="Orange"]I would like to thank the following:[/COLOR][/b]
[COLOR="Gray"][i](For providing resources and their awesome projects)[/i][/COLOR]
[url="https://wiki.esoui.com/Main_Page"][color=#fa9c1b]ESOUI Wiki[/color][/url]
[url="https://github.com/esoui/esoui"][color=#fa9c1b]@sirinsidiator[/color][/url]
[url="https://www.esoui.com/downloads/info2125-LibAsync.html"][color=#fa9c1b]LibAsync[/color][/url]

[b][COLOR="Orange"]Testers & Suggestions:[/COLOR][/b]
[color="#FF69B4"]@Drakius192[/color]

[b][color=#9CD04C]Check out my other addons/projects:[/color][/b]

[url="https://www.esoui.com/downloads/fileinfo.php?id=4388#info"][color=#fa9c1b]Auto Lua Memory Cleaner[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4116#info"][color=#fa9c1b]Permanent Memento[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=3249#info"][color=#fa9c1b]Tamriel Trade Center, HarvestMap, ESO-Hub, ESOUI Auto-Updater[/color][/url] [COLOR="Gray"][i](Linux, macOS, SteamDeck, & Windows)[/i][/COLOR]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4965#info"][color=#fa9c1b]APH Search[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4964#info"][color=#fa9c1b]APH-On Manager[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4963#info"][color=#fa9c1b]APH Profiler[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4962#info"][color=#fa9c1b]APH FPS Graph[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4961#info"][color=#fa9c1b]APH CodeRunner[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4922#info"][color=#fa9c1b]Character Bound Item Hider[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4923#info"][color=#fa9c1b]One APH a Time[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4960#info"][color=#fa9c1b]ALC Benchmark[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4917#info"][color=#fa9c1b]LibAPH[/color][/url]

[b][color=#ff3300][SIZE="4"]BUG REPORTS[/SIZE][/color][/b]
If you encounter any issues, please submit a report [url="https://www.esoui.com/portal.php?id=360&a=listbugs"]here[/url]
For feature requests, please submit them [url="https://www.esoui.com/portal.php?id=360&a=listfeatures"]here[/url]
[/center]