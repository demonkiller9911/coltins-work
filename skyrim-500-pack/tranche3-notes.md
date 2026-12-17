# Tranche 3 checkpoint notes (2026-12-17, in progress)

Profile Bigger Faster Fuller, start Active 156. Default/PAWEL untouched.
Chrome window 3410990 (clean Nexus), MO2 window 12059720.
Flow: ctrl+l, type files URL, observe, click Mod manager download button element, requirements dialog -> observe changes -> click Download element number, observe changes, click_element label Slow download. Direct slow page: ?tab=files&file_id=<id>&nmm=1 then verify file name/size in text, click Slow download label.
MO2 downloads: C:\Users\USER\AppData\Local\ModOrganizer\Skyrim Special Edition\downloads ; downloads queue sequentially behind big files.

## Downloads queued (Slow clicked)
- 195 NotWL 63604 main v3.14 1.6GB file_id 661793 (downloading, 146MB at 18:43 UTC)
- 196 Aspens Ablaze 39998 main v2.39 215.5MB file_id 687367 (queued 0 bytes)
- 197 Enhanced Landscapes 18162 v2.0 15MB file_id 224432 + update v2.0.1 13.5MB file_id 229692 (install main then merge update same name)

- 198 Northern Roads 77530 main 172.7MB v1.3.1 file_id 391852 (Grass Patch misc 1KB not downloaded, check NR Patch FOMOD grass)
- 199 NR Patch Collection 77386 main 49.3MB v1.41.1 file_id 812353 (misc Landscape+Water Fixes patch 2.8MB not downloaded, check if SLWF installed)
- 200 Interesting Roads 42749 main 472KB v1.1 file_id 171693

- 201 Folkvangr 44899 main v1.3 309.5MB file_id 196917
- 202 Origins of Forest 45719 tweaked highlights v1.4.8 42.5MB file_id 326244
- 203 NGIO 42161 NGIO-NG v2.3.3 1.7MB file_id 855944, page says supports AE 1.6 and 1.7 (beta 2.4 skipped)

- 204 Pine Shrubs 94791 main 5.9MB file_id 405900 (uncompressed author resource skipped)
- 205 Mari Flora 45952 High 744.2MB file_id 197654
- 206 Mountain Flowers 41312 main 12.2MB file_id 284821 + Hearthfire Patch 21KB file_id 296828 (install both)

- 207 Thistle 67619 main 20.9MB file_id 351138
- 208 WiZkiD Plants 169665 main 239MB file_id 709187
- 209 Shrubbery 108442 2K 214.3MB file_id 822127 (FOMOD BOS/non-PBR at install)
- 210 Freak's Floral Fields SKIPPED: full grass overhaul, conflicts Folkvangr pick

- 211 Fallen Trees 8767 main 89KB file_id 47185 + Patch 27834 3KB file_id 101367
- 212 Downed Logs 131964 NOTWL3 Version One 36.1MB file_id 641508 (hassle-free vanilla mushrooms, avoids floating)
- 213 Faultier 125308: Landscapes 2k 1.1GB chosen over 4k 3.0GB per plan 2K/VRAM rule + Landscape JSON fix 2KB; verify CS/PGPatcher before enable

- 213 Faultier Landscapes 2k file_id 644663 + JSON fix file_id 714948 queued
- 214 No Snow 518 main 10.5MB file_id 4489 + mesh fix 120KB file_id 619665 + JK patch 17026 main 43KB file_id 53612 (BOYD/Dawnstar optional skipped)

- 215 Snowy AF 8639 main 97.3MB file_id 55174 + JK patch file_id 91609 + Capital patch Snowy Capital AF Windhelm 114778 8KB file_id 483242 (Capital overlap patched, load WindhelmSSE > Snowy AF > Snowy Capital)

- 216 Glacierslab 24178 Community Shaders file 185.7MB file_id 462339 (one ice replacer)
- 217 Blended Shorelines SKIPPED: original 41300 file says For SE version <1.6, pack is 1.7.104; Universal 88998 is xEdit/Synthesis/SKSE+AddLib patcher, 1.7 DLL unverified; CS water blending covers shores

- 218 Shores 140081 Part One 121.2MB file_id 790599 + Part Two Creative Commons Attribution 76.6MB file_id 602219 + Better Shipwreck Boards optional 8.9MB file_id 792541

- 219 Depths of Skyrim 26913 main v1.1.7 103.2MB file_id 175564 queued
- 220 Unique Border Gates Fixes standalone 34950 main 12.9MB file_id 430669 queued (no NR/SMIM optional seen in first optionals)
- 221 Ryn Standing Stones 64969 main v1.8 716KB file_id 643771 + Patch Collection 76913 main 769KB file_id 549102 + USSEP Patch 71KB file_id 549106 queued
- 222 Ancient Land 22900 standard v2.2 697KB file_id 170200 (No Whiterun Doomstones variant skipped) + Patches 54140 FOMOD 417KB file_id 409513 queued (changelog: Northern Roads patch included)
- 223 Nordic Ruins SSE 20382 v2.0 703KB file_id 100247 queued
- 224 Grass Fixes CC 61777 main v1.2 6.8MB file_id 302084 queued (FOMOD: Fishing/Saints only)
- Extra patches queued: NotWL Patch Collection optional 63604 59.1MB file_id 613478; Aspens Dawn of Skyrim patch optional 39998 6KB file_id 585798
- NR Landscape and Water Fixes patch misc 77386 file_id 577451 SKIPPED: page text says no longer supported, does not cover all conflicts
- All downloads queued, none installed yet. Next: check MO2 downloads folder, install in plan order.

## Verified Nexus IDs remaining
NotWL Patch Collection = optional file on 63604 (59.1MB); Aspens Dawn patch = optional on 39998 (6KB)
198 Northern Roads 77530; 199 NR Patch Collection 77386; 200 Interesting Roads 42749
201 Folkvangr 44899 (grass pick, disable Skoglendi if conflict, cache defer); 202 Origins of Forest 45719
203 No Grass In Objects 42161 v2.3.0 updated 23 Nov 2026 (verify 1.7.104 on page, else skip)
204 DrJacopo 3D Pine Shrubs 94791 (original; Fixes/PBR 178916 not needed)
205 Mari's Flora 45952 High 744.2MB; 206 Mountain Flowers 41312; 207 Thistle 67619
208 WiZkiD Plants 169665; 209 Shrubbery Symphony 108442 (BOS, 2K, non-PBR)
210 Freak's Floral Fields 125349 SKIP likely: full grass overhaul conflicts Folkvangr
211 Fallen Trees 8767 + Patch 27834; 212 Diverse Downed Logs 131964 NotWL version
213 Faultier PBR 125308 Landscapes file (check CS/PGPatcher before enable; NR replaces Blended Roads req)
214 No Snow Under Roof 518 + mesh fix + JK patch 17026
215 Snowy AF Windhelm 8639 (Capital Windhelm overlap unverified, check before enable)
216 Glacierslab 24178 one ice replacer; 217 Blended Shorelines 41300 (not Universal 88998)
218 Shores of Skyrim 140081 both parts; 219 Depths of Skyrim 26913 (iMaxGrassTypesPerTexure>=7)
220 Unique Border Gates Fixes standalone 34950; 221 Ryn Standing Stones 64969 + patch coll 76913
222 Ancient Land 22900 + patches 54140; 223 Nordic Ruins SSE 20382
224 Grass Fixes CC 61777 Fishing/Saints only, no paid AE
Environs modules 91160 non-AE only if time; JK interiors deferred.
Gate: missing masters (backup plugins.txt/loadorder.txt first), re-enable Redbag Solitude Docks NotWL patch if master present, SKSE menu 2min, intro, quit no save. Paper/moreHUD x2/Scrambled stay disabled.

## Resume 2026-12-17 14:02 EST PAUSED foreground_required
NotWL was disabled at resume (Active 156), re-enabled, Active 157. Downloads still parallel-downloading 19:03 UTC: NR/Folkvangr/Mari/Glacierslab/WiZkiD/Faultier2k each ~124MB, Aspens ~36MB; NotWL Patch Collection + Depths completed. Downed Logs unfinished stuck 48,713 bytes, requeue needed. Shrubbery no 4K (1K/2K only per description), keep 2K 224.7MB. Faultier 4k exists ~3.0GB, file_id unverified, not queued. Chrome activate 3410990 foreground_required, paused no retry, no installs yet this resume beyond NotWL enable.
