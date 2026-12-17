# COLTIN'S SKYRIM: BIGGER, FASTER, FULLER — 500-Mod Pack Plan

**Exact counted entries in this plan: 511** (numbered list below, foundation included; generated outputs/patch reruns counted as install slots, duplicates noted install-once)
**Designed:** Thu Dec 17, 2026, overnight while Coltin sleeps. **Status: design only, nothing in this plan beyond the 44-mod foundation is installed yet.**
**Runtime:** Skyrim SE 1.7.104, SKSE 2.3.1, MO2 profile Default, RX 9070 XT 1440p/165Hz, FOV 130, Community Shaders (not ENB).
**Hard constraints:** No full Anniversary Edition upgrade owned — only free CC Fishing, Saints & Seducers, Survival Mode, Rare Curios. Any mod/patch/FOMOD option requiring paid CC masters is EXCLUDED. Scrambled Bugs excluded until author updates for 1.7.104. Graphics mods individually not huge (no Skyland AIO / 202X full). Install target D: drive (~583 GB free Dec 16), never E: Dave (disconnects).

## Design pillars (Coltin's words, translated)
1. **Full variety, lift everything** — not one aspect. Every system gets bigger: cities, combat, magic, gear, creatures, quests, audio, UI, survival.
2. **Visuals extremely beautiful as possible** — Community Shaders full features, Lux/Azurite, max-quality INIs already set, 2K textures at 1440p (4K hero items only, VRAM discipline), small/medium replacers layered, no giant AIO.
3. **Warframe-ish fast combat, do not slow him down** — see translation section below.
4. **More weapons and armors, stylish** — large gear tranche, distribution via SPID/SkyPatcher/OWL so NPCs wear it too.
5. **Cities bigger bigger bigger — main thing** — full JK+Dawn+Capital+Greater Markarth+RedBag+COTN/Great Cities stack, installed early, before a fresh run. True lore scale (kilometers, tens of thousands) is beyond the engine; this is the biggest believable stack that exists, plus Crowded Streets crowds on top.
6. **New lands, fill the entire damn map** — Bruma, Wyrmstooth, Falskaar, Vicn trilogy, LOTD, plus Schlitzohr villages, Environs, farms, POI/dungeon density. Reference-handle limit is the ceiling: large lands added one tranche at a time with save backups.
7. **Redesign the whole game, keep its identity** — vanilla-plus, lore-friendly, Skyrim still recognizably Skyrim. Exclude total conversions, anime, modern, joke, identity-breaking mods. Every pick must pass: bigger / faster / more beautiful / more filled, still Skyrim.

## How Warframe speed translates to Skyrim
Already in: True Directional Movement (run where you point, target lock), Precision (weapon collision), SmoothCam, Display Tweaks 165 FPS physics, FOV 130.
Added in combat tranche: BFCO attack framework (fast combo chains, jump/swim/charge attacks, vanilla attack-speed perks preserved so Ordinator still works — chosen over original MCO which ignores attack-speed/directional perks), TK Dodge RE (script-free dodge roll/step), Jump Behavior Overhaul + EVG Animated Traversal (air mobility, climbing), Valhalla Combat 1.7.104 build (parry, stun, executions — fast aggressive loop), Leviathan/Vanargand/Elden Rim movesets (fast stylish swings, BFCO-convertible), Mortal Enemies (no enemy aimbot tracking), movement/sprint tuning (raise sprint speed, cut stamina drain), Goetia casting animations. Compatibility verified in research: BFCO/MCO movesets list Precision required/recommended and TDM highly recommended; Valhalla requires Precision+TrueHUD and must not stack Wildcat/Smilodon/Blade and Blunt; behavior mods need a Pandora rerun after install, OAR-only packs do not. No slowing systems: no heavy stamina-lock combat overhauls, no slow animation packs.

## Storage estimate
Foundation installed archives already several GB. Full pack estimate: **220–380 GB installed + 120–220 GB downloads** depending on texture choices (Nature of the Wild Lands ~3.5GB, Bruma/LOTD/Vicn lands, city stack, gear packs are the big blocks). D: ~583 GB free fits installed + downloads if downloads are pruned per tranche; do not keep every archive forever. E: Dave avoided.

## Honest install-time warning
Nexus free downloads are throttled (~3 MB/s seen) and every mod is download + FOMOD + enable + patch check. 460+ additions is **weeks of tranche sessions, not one night**, unless Nexus Premium/Wabbajack route is chosen later. Each tranche ends with a launch test gate; a failed gate stops the next tranche until fixed. DLL mods are the 1.7.104 risk group: verify each DLL file/version on its Nexus page at download time, never guess IDs (entries below say ID unverified where research did not verify).

## Save warning (read before Tranche 2)
Capital Windhelm, COTN, Great Cities of JK's North, AI Overhaul, LOTD, Imperious/Andromeda, Ordinator all want a **new game**. PAWEL (100% save) stays backed up and playable on the foundation profile; the 500-pack is a **new MO2 profile + new character**, or PAWEL is cloned and accepted as incomplete for LOTD/city tracking. Recommended: copy profile, new character for the pack, PAWEL untouched.

## Tranche plan (weighted: cities/locations early, combat speed core, visuals max, gear + new lands large)
- **Tranche 0 — Foundation (DONE Dec 17):** 44 active, menu + PAWEL load verified, 150–165 FPS. Gate passed.
- **Tranche 1 — Framework + UI + audio core:** DLL frameworks, TrueHUD/SkyHUD/CNO, AOS+ISC integration. Gate: menu, MCMs open, no DLL loader errors, FPS cap holds.
- **Tranche 2 — CITIES (main thing):** JK + Dawn + combo patch, Capital Whiterun/Windhelm, Greater Markarth, RedBag Solitude, Riften districts, COTN + Great Cities + JK's North patch, outskirts, Schlitzohr villages. Gate: new character, walk every capital daytime, Crowded Streets spawns, no navmesh falling NPCs, FPS in Whiterun/Riften recorded.
- **Tranche 3 — Locations/landscape fill:** Northern Roads + patches, NotWL, Folkvangr, landscape fixes, POI density, farms/Environs. Gate: cross-map run Whiterun→Riften→Solitude, grass cache, no floating/clipping roads.
- **Tranche 4 — Visuals max:** Lux Orbis, CS features on (SSGI tuned), texture/mesh replacers, snow/water/mountains. Gate: interiors/exteriors day/night/rain screenshots, VRAM + FPS at 1440p.
- **Tranche 5 — Combat speed core:** BFCO + OAR/AMR/Payload, TK Dodge, Jump/Traversal, Valhalla, movesets, Pandora rerun. Gate: combat test vs bandits/draugr/dragon, dodge/parry/lock-on feel, no T-pose.
- **Tranche 6 — Magic/perks/races:** Ordinator+Odin+Apocalypse+Andromeda+Imperious+Enai suite. Gate: new character build test, spell/perk menus, no duplicate foundations.
- **Tranche 7 — Weapons/armor stylish (large):** WACCF/ACE, Immersive Armors/Weapons SPID route, NordWarUA, OWL distribution. Gate: NPC outfits varied, loot tables sane, bashed patch.
- **Tranche 8 — NPCs/creatures:** AI Overhaul, Northbourne/Modpocalypse EasyNPC merge, SIC/Beasts/dragons/Mihail selective. Gate: no dark faces, city FPS, dragon fight.
- **Tranche 9 — New lands/quests (large, one land per sub-step):** LOTD first on new save, then Wyrmstooth, Bruma 2.0, Falskaar, Vigilant→Unslaad→Glenmoril(optional), Beyond Reach/Chanterelle as alternatives if reference limit warns. Gate per land: enter, quest start, return to Skyrim, save size + reference check.
- **Tranche 10 — Immersion/survival/economy + final patches:** SunHelm OR CC Survival (not both), crafting/economy/housing, DynDOLOD/xLODGen/grass cache, bashed patch, final patch-hub selections, load-order audit. Gate: 2-hour play session, save/reload, crash log empty.

## Known conflicts / excluded alternatives (do not stack)
- One each: weather (Azurite), interior lighting (Lux, not ELFX), perk core (Ordinator, not Vokrii/Adamant), magic foundation (Odin, not Mysticism), stones (Andromeda), races (Imperious), combat core (Valhalla, not Wildcat/Smilodon/Blade and Blunt/Ultimate Combat), attack framework (BFCO, not MCO/SkySA/ABR/CGO as framework), dodge (TK Dodge RE or DMCO), AI (AI Overhaul, not Immersive Citizens), roads (Northern Roads or Skyrim Better Roads), tree base (NotWL or Ulvenwald/Happy Little Trees), grass (Folkvangr/Skoglendi route, not Verdant stack), dragon overhaul (Deadly Dragons or Dragon War), needs (SunHelm or iNeed/Frostfall/CC Survival penalties), economy (Trade and Barter or EOSI), UI skin (Dear Diary family), map (FWMF or Quality World Map), music (Chapter II primary).
- Solitude: RedBag recommended; Great City of Solitude only via outskirts patch route (120851, ~12GB VRAM/40GB RAM spikes reported — test, risky).
- Whiterun patch routes: 85797 route OR GG's 93224 route, not both.
- AE EXCLUDE examples: Civilization bundle, Tundra Homestead overhaul, Anniversary Re-Cut, full CC patch compendiums, any paid-CC masters in FOMODs (leave unticked).
- Identity EXCLUDE: total conversions, anime/modern/joke mods, ENB pipeline, giant AIO texture packs by size rule.

## The counted list
Entries without a verified Nexus ID say ID unverified — search exact name at install, do not guess.


### Foundation already installed and stable (Dec 17, 2026) — 44 active (44)

1. SKSE64 2.3.1 — Nexus 30379 — game root, launch via MO2
2. Address Library All in One v13 — Nexus 32444 — 1.7.104
3. Unofficial Skyrim Special Edition Patch — Nexus 266 — needs only free CC
4. SSE Engine Fixes 7.0.21 — Nexus 17230 — beta, verified loading
5. SSE Display Tweaks — Nexus 34705 — cap 165, physics/mouse fixes
6. Crash Logger SSE AE VR — Nexus 59818
7. MCM Helper — Nexus 53000
8. Bug Fixes SSE Anniversary — Nexus 33261
9. Community Shaders 2.0.6 — Nexus 86492 — not ENB
10. Assorted Mesh Fixes — Nexus 32117 — CS requirement
11. SMIM Full — Nexus 659
12. Azurite Weathers III — Nexus 42731 — sole weather
13. Lux — Nexus 43158 — sole interior lighting; archive 7.0
14. Lux Via — Nexus 63588
15. Lux Patch Hub — Nexus 113002 — only patches for installed mods
16. Embers XD — Nexus 37085
17. Water for ENB - Shades of Skyrim — Nexus 37061 — CS variant, 4K
18. Fabled Forests — Nexus 94462 — Mythic Proportions
19. Skoglendi — Nexus 93944 — grass
20. Blended Roads — Nexus 8834 — REALly Blended + SMIM patch
21. SmoothCam — Nexus 41252 — FOV 130 keeper
22. True Directional Movement — Nexus 51614
23. Precision — Nexus 72347
24. Pandora Behaviour Engine — Nexus 133232 — replaces Nemesis/FNIS
25. Pandora Output — ID unverified — generated locally, priority bottom
26. Base Object Swapper — Nexus 60805
27. Keyword Item Distributor — Nexus 55728
28. SkyPatcher — Nexus 106659
29. ConsoleUtilSSE NG — Nexus 76649
30. UIExtensions — Nexus 17561
31. RaceMenu Anniversary Edition — Nexus 19080 — beta
32. Immersive Sounds Compendium — Nexus 523
33. Crowded Streets — Nexus 127723 — dynamic crowds, zero cell edits
34. SkyUI — Nexus 12604
35. powerofthree's Tweaks — Nexus 51073
36. powerofthree's Papyrus Extender — Nexus 22854
37. PapyrusUtil AE SE — Nexus 13048
38. JContainers SE — Nexus 16495
39. Spell Perk Item Distributor (SPID) — Nexus 36869
40. B612 UI components — ID unverified
41. Equip Enchantment Fix — Nexus 42839
42. Enchantments and Potions Work for NPCs — ID unverified — SPID ini
43. Skyrim World Randomizer (WIP) — ID unverified — chaos slot, disable if unstable
44. hydrorando chaos distribution — ID unverified — SPID inis

### Framework / fixes / stability (additions) (20)

45. Papyrus Tweaks NG — Nexus 77779 — DLL check 1.7.104
46. Skyrim Priority SSE/AE — Nexus 50129 — DLL check
47. Actor Limit Fix — ID unverified — large battles
48. Animation Queue Fix — ID unverified — DLL check
49. FormList Manipulator — ID unverified
50. Dynamic String Distributor — ID unverified
51. More Informative Console — Nexus 19250 — debugging essential
52. Fuz Ro D-oh - Silent Voice — Nexus 15109 — quest mod requirement
53. XP32 Maximum Skeleton Special Extended — Nexus 1988 — before animation mods
54. Open Animation Replacer — ID unverified — replaces DAR, BFCO requirement
55. Mfg Fix — Nexus 11669 — facial expressions
56. Unofficial Material Fix — ID unverified — after SMIM/mesh fixes
57. Flickering Meshes Fix — ID unverified — check Assorted overlap
58. Skyrim Landscape and Water Fixes — ID unverified — Blended Roads patch if offered
59. Landscape Fixes for Grass Mods — ID unverified — Skoglendi requirement
60. Vanilla Script (micro)Optimizations — ID unverified — USSEP overlap check
61. eFPS - Exterior FPS Boost — Nexus 54907 — city patches required, test Whiterun/Riften
62. Animation Motion Revolution — ID unverified — BFCO/moveset requirement
63. Payload Interpreter — ID unverified — moveset requirement
64. Behavior Data Injector — ID unverified — SCAR 2.0/BFCO packs

### UI / HUD / menus / maps (20)

65. SkyHUD — ID unverified — UI skin patches
66. TrueHUD — ID unverified — Valhalla requirement, 1.7 build
67. Compass Navigation Overhaul SKSE Menu Framework — Nexus 189628 — fork verified 1.7.104; not original+fork
68. Infinity UI — ID unverified — CNO requirement, DLL check
69. Better Dialogue Controls — ID unverified
70. Better MessageBox Controls — ID unverified
71. Dear Diary Dark Mode — ID unverified — one UI skin family only
72. New Horizons UI — Nexus 87113 — Dear Diary based
73. Flat World Map Framework — ID unverified — one map system only
74. Duncan's Paper Maps for FWMF — Nexus 55025 — Bruma 2.0+/Wyrmstooth/Falskaar
75. Map Markers Complete — ID unverified — one marker suite
76. Even Better Quest Objectives — ID unverified — quest mod patches
77. moreHUD SE — ID unverified — avoid TrueHUD duplicates
78. moreHUD Inventory Edition — ID unverified
79. QuickLoot EE — ID unverified — DLL check 1.7.104
80. Wheeler - Quick Action Wheel — ID unverified — one wheel system
81. SkyUI SE - Flashing Savegames Fix — Nexus 20406 — verify needed on 1.7.104
82. Difficulty Persistence Fix — ID unverified — DLL check
83. Categorized Favorites Menu — ID unverified
84. Display Enemy Level — ID unverified — one display source

### Graphics / textures / meshes (small-medium only, no giant AIO) (35)

85. SMIM - Quality Addon — Nexus 44388 — overwrite SMIM
86. Misc. SMIM Fixes — ID unverified
87. Dlizzio's Mesh Fixes — Nexus 39260 — parallax patch only if parallax used
88. Ruins Clutter Improved SE — Nexus 5870 — after SMIM
89. High Poly Project — ID unverified — overwrite order vs SMIM
90. Majestic Mountains — ID unverified — DynDOLOD LOD
91. Simplicity of Snow — ID unverified — pick vs Better Dynamic Snow, one system
92. Better Dynamic Ash — ID unverified — Solstheim
93. Ice Cave Parallax Improved — ID unverified — CS parallax
94. Glorious Glaciers — ID unverified
95. Simplicity of Sea — ID unverified — Water for ENB overwrite order
96. Tamrielic Textures SE 1 - Landscapes — ID unverified — ONE landscape base, 2K at 1440p
97. Blended Roads Retexture by Pfuscher — ID unverified — small, not 202X pack
98. Frankly HD Imperial Armor and Weapons — ID unverified
99. Frankly HD Dawnguard Armor and Weapons — ID unverified
100. Frankly HD Nightingale Armor and Weapons — ID unverified
101. Frankly HD Shrouded Armor — ID unverified
102. Improved Closefaced Helmets — ID unverified
103. Rustic Windows SE — ID unverified
104. RUSTIC SOULGEMS — ID unverified
105. RUSTIC ALCHEMY and ENCHANTING TABLES — ID unverified
106. Forgotten Retex Project — ID unverified
107. ElSopa - Potions Redone — ID unverified
108. ElSopa - Quivers Redone — ID unverified
109. Book Covers Skyrim SE — ID unverified — USSEP/WACCF patches
110. HD Unique Handmade Signs — ID unverified — JK patch check
111. Detailed Rugs — ID unverified
112. Peltapalooza — ID unverified
113. Designs of the Nords — ID unverified
114. High Poly Vanilla Hair — ID unverified
115. Forgotten Retex Project - Clutter — ID unverified — partial overwrite only
116. Cathedral Armory 2K — ID unverified — armor textures 2K, not 4K everything
117. Xavbio Armor Retextures 2K — ID unverified — choose vs Cathedral by overwrite
118. ElSopa HD Shields — ID unverified
119. ArteFakes - Unique Artifacts Replacer — ID unverified — overwrite last

### Lighting / weather / effects (20)

120. Lux Orbis — Nexus 56095 — exterior lighting; Lux>Orbis>Via order
121. Lux Orbis Patch Hub — ID unverified — skip AE-CC patches
122. Lux Via Patch Hub — ID unverified — skip AE-CC patches
123. Azurite Weathers III - Enhanced — Nexus 150269 — optional, after Azurite
124. Enhanced Volumetric Lighting and Shadows — ID unverified — Azurite patch, FPS cost
125. Light Placer — Nexus 135224 — optional, Lux covers interiors
126. Mists of Tamriel — ID unverified — Azurite Enhanced patch variant
127. Storm Lightning for SSE — ID unverified
128. Wet and Cold SE — Nexus 644 — script load, check 1.7.104
129. R.A.S.S. Rain Ash and Snow Shaders — ID unverified — CS compatibility check
130. Splashes of Storms — ID unverified — pairs CS Wetness
131. Dust Effects by HHaleyy — ID unverified — Lux friendly
132. Immersive Smokes — ID unverified
133. Ultimate HD Fire Effects — ID unverified — Embers XD wins meshes
134. CS Feature: Light Limit Fix — ID unverified — bundled in CS 2.0.6, enable in menu
135. CS Feature: Grass Lighting — ID unverified — bundled, enable
136. CS Feature: Grass Collision — ID unverified — bundled, test FPS
137. CS Feature: Screen Space Global Illumination — Nexus 130375 — heaviest, tune quality
138. CS Feature: Cloud Shadows — ID unverified — bundled, Azurite pairing
139. CS Feature: Terrain Shadows — ID unverified — bundled, enable

### Cities / towns expansion (biggest lore-scale stack) (55)

140. JK's Skyrim — Nexus 6289 — base layer all holds
141. Dawn of Skyrim Director's Cut — Nexus 9074 — five major cities
142. JK's Skyrim - Dawn of Skyrim Patch — Nexus 16852 — required, old 2021, test
143. Capital Whiterun Expansion — Nexus 37982 — 14 buildings, ~22 NPCs
144. More Capital Whiterun Expansion patches — Nexus 85797 — JK+Dawn+Capital fixes, Lux, Fishing
145. Capital Windhelm Expansion — Nexus 42990 — 40+ NPCs arena, NEW GAME recommended
146. Greater Markarth Expansion — Nexus 61535 — use JK+Dawn patch file, USSEP req
147. RedBag's Solitude — Nexus 42052 — 20 houses/59 citizens, recommended pick
148. Riften Extension - Southwoods District — Nexus 47074 — outside walls, JK/Dawn compatible
149. Riften Extension - Northshore District — ID unverified — Southwoods companion
150. Riften Docks Overhaul — Nexus 40021 — Southwoods patch pairing
151. Cities of the North - Dawnstar — Nexus 28952 — JK patch provided
152. Cities of the North - Falkreath — Nexus 56731 — JK patch collection
153. Cities of the North - Morthal — Nexus 34168 — new save recommended
154. Cities of the North - Winterhold — Nexus 40088 — new save recommended
155. The Great Cities - Minor Cities and Towns — Nexus 20272 — minor hold layouts
156. The Great Cities of JK's North Patch — Nexus 33687 — merges JK+COTN+TGC, NEW GAME required
157. The Great Town of Ivarstead — Nexus 34505 — JK patch separate
158. The Great Town of Karthwasten — ID unverified
159. The Great Town of Shor's Stone — Nexus 35977
160. The Great Village of Kynesgrove — ID unverified
161. The Great Village of Old Hroldan — ID unverified
162. The Great Village of Mixwater Mill — ID unverified
163. JK's Whiterun Outskirts — ID unverified — patch via Whiterun Exteriors collection
164. JK's Riften Outskirts — ID unverified — Southwoods patch collection 91642
165. JK's Windhelm Outskirts — ID unverified — Capital Windhelm overlap check
166. JK's Markarth Outskirts — ID unverified — Greater Markarth overlap check
167. JK's Solitude Outskirts — ID unverified — RedBag route patch
168. Ryn's Whiterun City Limits — ID unverified — patch via collection
169. Whiterun Exteriors Patch Collection — Nexus 78920 — essential stacking Capital+JK+Ryn
170. Whiterun Has Walls — ID unverified — JK/Dawn/Capital patches
171. Fortified Whiterun — ID unverified — Capital patch
172. Dark's Whiterun Market — ID unverified — eFPS patch check
173. Solitude Docks Updated — ID unverified — RedBag patch next entry
174. Redbag's Solitude Docks Updated patch — Nexus 50626 — new game recommended
175. Solitude Weaver's Lane — Nexus 119955 — RedBag compatible
176. Markarth Entrance Overhaul Fixed — ID unverified — Greater Markarth patch
177. Balthazar's Bookshop — ID unverified — Greater Markarth patch
178. Skyrim Sewers — ID unverified — Greater Markarth + RedBag compatible
179. Quaint Raven Rock — Nexus 20851
180. Windhelm Lighthouse SSE — Nexus 22315
181. JK's Interiors AIO — ID unverified — Lux patch per interior
182. Amber Guard (Schlitzohr) — ID unverified — Northern Roads patch
183. Granite Hill Village (Schlitzohr) — ID unverified
184. Oakwood (Schlitzohr) — ID unverified
185. Stonehills (Schlitzohr) — ID unverified
186. Laintar Dale (Schlitzohr) — ID unverified
187. Reich Corigate (Schlitzohr) — ID unverified
188. Anga's Mill - COTN Addon — ID unverified
189. Half-Moon Mill - COTN Addon — ID unverified
190. Ryn's Farms AIO — ID unverified — skip Goldenhills/Farming CC files, AE EXCLUDE those
191. Environs modules (non-AE only) — ID unverified — check each module masters
192. City Trees — Nexus 35546 — patch vs JK/Dawn/Capital
193. Spaghetti's Cities AIO — ID unverified — ALTERNATIVE clutter, do not stack blindly
194. GG's Capital JK's Whiterun — Nexus 93224 — ALTERNATIVE patch route, not with 85797 route

### Landscape / flora / roads (30)

195. Nature of the Wild Lands — Nexus 63604 — tree base pick, ~3.5GB, city patches
196. Aspens Ablaze — ID unverified — Rift aspens
197. Enhanced Landscapes — ID unverified — city/road patches required
198. Northern Roads — Nexus 77530 — pick OR Skyrim Better Roads, patches mandatory
199. Northern Roads Patch Collection — Nexus 77386 — Capital/COTN/Southwoods, load near bottom
200. Interesting Roads — ID unverified — Northern Roads patch
201. Folkvangr — ID unverified — grass pick, grass cache/DynDOLOD
202. Origins of Forest — ID unverified — performance cost
203. No Grass In Objects — ID unverified — DLL verify 1.7.104
204. Cathedral - 3D Pine Shrubs — ID unverified
205. Mari's Flora — ID unverified — load before vegetation
206. Cathedral Mountain Flowers — ID unverified
207. DrJacopo's 3D Thistle — ID unverified
208. WiZkiD Plants Addon — ID unverified
209. Shrubbery Symphony — ID unverified
210. Freak's Floral Fields — ID unverified
211. Immersive Fallen Trees — ID unverified — tree base patch
212. Diverse Downed Logs — ID unverified — NotWL version
213. Faultier's Landscapes PBR — ID unverified — CS PBR pick
214. No Snow Under the Roof — ID unverified — COTN/JK patches
215. Snowy AF Windhelm — ID unverified — Capital Windhelm overlap
216. Skyrim Ice Meshes / Glacierslab — ID unverified — one ice replacer
217. Blended Shorelines — ID unverified
218. Shores of Skyrim — ID unverified
219. Depths of Skyrim — ID unverified — underwater flora
220. Unique Border Gates — ID unverified — Northern Roads patch
221. Ryn's Standing Stones — ID unverified
222. Ancient Land — ID unverified — roads patch
223. Nordic Ruins of Skyrim — ID unverified — Northern Roads patch
224. Grass Fixes for Creation Club Mods — Nexus 61777 — ONLY Fishing/Saints modules, AE modules EXCLUDE

### NPCs / appearance / population (36)

225. AI Overhaul SSE — ID unverified — AI base pick, JK/COTN/Capital patches, new game if switching
226. Northbourne NPCs of Whiterun Hold — ID unverified — AI Overhaul patch
227. Northbourne NPCs of the Rift — ID unverified
228. Northbourne NPCs of Haafingar — ID unverified
229. Northbourne NPCs of Falkreath Hold — ID unverified
230. Northbourne NPCs of Hjaalmarch — Nexus 62213
231. Northbourne NPCs of Winterhold — ID unverified
232. Northbourne NPCs Resources — Nexus 101466 — required
233. Modpocalypse NPCs - All Vanilla NPCs — ID unverified — EasyNPC merge
234. Bijin NPCs AIO — ID unverified — EasyNPC merge
235. Pandorable's NPCs AIO — ID unverified — EasyNPC merge
236. Kalilies NPCs — ID unverified — EasyNPC merge
237. Metalsabers Beautiful Orcs of Skyrim — ID unverified
238. RS Children Overhaul — ID unverified — city/NPC patches
239. Fluffworks — ID unverified — beast race fur
240. High Poly Head — ID unverified — VectorPlexus, Northbourne requirement
241. Expressive Facial Animation - Female — ID unverified
242. Expressive Facial Animation - Male — ID unverified
243. The Eyes of Beauty SSE — ID unverified
244. Superior Lore-Friendly Hair — ID unverified
245. KS Hairdos SSE — ID unverified — NPC replacer resource
246. Salt and Wind — ID unverified — hair textures
247. Beards — ID unverified
248. Brows — ID unverified
249. Tempered Skins Females/Males — ID unverified — one skin set
250. CBBE / 3BA — ID unverified — body base, refits required
251. HIMBO — ID unverified — male body base
252. EasyNPC — ID unverified — tool, merge replacers, essential
253. Citizens of Tamriel — ID unverified
254. Interesting NPCs SE (3DNPC) — ID unverified — large, PAWEL quest check
255. Inconsequential NPCs — ID unverified — Dawn compatible
256. Immersive Patrols SE — ID unverified — AI Overhaul compatible
257. Travellers of Skyrim — ID unverified — script caution with Crowded Streets
258. Extended Encounters — ID unverified
259. More to Say — ID unverified — dialogue expansion
260. Relationship Dialogue Overhaul — ID unverified — AI/follower patches

### Creatures / animals / dragons (30)

261. SkyTEST - Realistic Animals and Predators SE — ID unverified — one animal AI base
262. SkyTEST Integration Project SE — Nexus 13428 — only relevant files
263. Skyrim Immersive Creatures SE — ID unverified — Patch Central required, MCM lore toggles
264. SIC Official Patch and Patch Central — ID unverified
265. Beasts of Tamriel — ID unverified — leveled merge with SIC
266. Animallica — ID unverified — SkyTEST patch check
267. Bellyaches Animal and Creature Pack SSE — Nexus 6839
268. Diverse Dragons Collection SE — ID unverified — Deadly Dragons patch
269. Splendor - Dragon Variants SE — ID unverified — merge or primary vs DDC
270. Deadly Dragons — Nexus 23723 — pick OR Dragon War, 1.7.x mentioned
271. Immersive Dragons SE — Nexus 18957 — Deadly Dragons compatibility
272. Bellyaches HD Dragon Replacer — ID unverified — overwrite order
273. Dragons Fall Down — Nexus 56317
274. Dragon Animation Replace — ID unverified — Pandora run after
275. 4thUnknown - Morrowind Creatures SE — Nexus 50435 — leveled merge
276. 4thUnknown - Goblins and Durzogs SE — Nexus 54409 — non-AE goblin route, verify masters
277. 4thUnknown - Dragons SE — Nexus 132218 — Deadly Dragons merge
278. Mihail - Harpies — Nexus 51477 — balance check
279. Mihail - High Minotaurs — Nexus 34392 — not with High Fantasy Pack
280. Mihail - Ancient Skeletons — Nexus 34368
281. Mihail - Coral Atronachs — ID unverified
282. Mihail - Cyclopes — ID unverified — balance warning
283. Mihail - Ogres and Ettins — ID unverified — bundle, no standalones
284. Mihail - Dwarven Colossus — ID unverified — boss, balance
285. Mihail - Bone Colossus — ID unverified — boss, balance
286. Immersive Horses — ID unverified — pick OR Convenient Horses
287. Realistic Horse Breeds by KrittaKitty — ID unverified — Immersive Horses patch
288. Meeko Reborn — ID unverified
289. Cats of Skyrim — ID unverified — spawn check
290. Birds of Skyrim SE — ID unverified — pick OR SkyBirds

### Combat / animation (Warframe-speed core) (45)

291. BFCO - Attack Behavior Framework — Nexus 117052 — core, Pandora run, incompatible MCO/SkySA/ABR/CGO as framework
292. SCAR - Skyrim Combos AI Revolution — ID unverified — NPC combos, check 1.7 build
293. Valhalla Combat 1.7.104 build via VaCSA — Nexus 196598 — parry/stun/executions, Precision+TrueHUD req, no Wildcat stack
294. Valhalla Combat AIO Race Mapping Patch — Nexus 184932 — ini only
295. TK Dodge RE — ID unverified — script-free dodge, Pandora patch, OR DMCO not both
296. Elden Counter — ID unverified — animations if VaCSA DLL built in
297. Stop On Slash — ID unverified — hitstop, remove DLL if VaCSA built in
298. Maxsu Poise / Poise Stagger Overhaul — ID unverified — tune vs Valhalla stun, no double stagger
299. Poisebreaker Addon — ID unverified — requires Poise
300. Mortal Enemies — ID unverified — de-aimbot, TDM lock synergy
301. Wait Your Turn - Enemy Circling — ID unverified — tune with SCAR
302. VioLens Killmove Mod SE — ID unverified — Valhalla execution overlap MCM
303. Archery Gameplay Overhaul — ID unverified — Pandora patch, TDM projectile check
304. Archery Locational Damage — ID unverified — DLL check 1.7
305. Book of Shadows — ID unverified — stealth, Ordinator Sneak check
306. Know Your Enemy Redux — ID unverified — KID integration
307. Enemy (R)Evolution of Skyrim — ID unverified — SPID distribution, tune
308. High Level Enemies Redux — ID unverified — leveled patch
309. Draugr Upgrades and Improvements — ID unverified — SCAR overlap check
310. Leviathan Animations II - Greatsword MCO — Nexus 94715 — BFCO convertible, AMR/OAR/SCAR
311. Leviathan Animations II - Battleaxe/Warhammer — ID unverified — verify exact pack names
312. Vanargand Animations II - Unarmed MCO — Nexus 110676 — Precision required
313. Vanargand Sword Dual Wield MCO — Nexus 65899 — TDM recommended
314. Vanargand One Handed/Dagger/Mace movesets — ID unverified — BFCO versions preferred
315. Elden Rim - Weapon Arts — ID unverified — stamina overlap Valhalla
316. Elden Rim Moveset Collection — ID unverified — BFCO version, OAR priorities
317. ER Twinblades SCAR Precision — Nexus 71864 — dual-end collision
318. Elder Creed - Blade BFCO — Nexus 75533 — OAR/AMR
319. Modern First-Person Animation Overhaul — Nexus 115525 — Precision compatible
320. Comprehensive First Person Animation Overhaul — ID unverified — OAR only, per weapon vs Modern FP
321. Goetia Animations - Magic Casting — ID unverified — OAR
322. Goetia Animations - Enchanted Staves — ID unverified — Odin pairing
323. Goetia Animations - Sneak/Sprint/Shout — ID unverified — TDM sprint check
324. Leviathan Idle/Sprint/Sneak — ID unverified — OAR
325. Vanargand Sneak Archery/Archery — ID unverified — AGO overlap
326. Conditional Armor Type Animations — ID unverified — OAR
327. EVG Conditional Idles — ID unverified — OAR
328. EVG Animation Variance — ID unverified — OAR
329. Gesture Animation Remix — ID unverified — OAR
330. EVG Animated Traversal — ID unverified — climbing, Pandora run, check 1.7
331. Jump Behavior Overhaul — ID unverified — air mobility, Pandora patch, BFCO jump test
332. Animated Armoury — ID unverified — spear/halberd/katana/claw, OAR+Pandora
333. Dwarven Centurion SCAR 2.0 MCO — Nexus 137805 — creature pack example, selective
334. Movement speed / sprint stamina tuning (Display Tweaks + MCM) — ID unverified — Warframe speed: raise sprint, lower stamina drain, test
335. Attack speed preservation check (BFCO vanilla speed) — ID unverified — Ordinator directional perks keep working

### Magic / perks / stones / races (one core each) (35)

336. Ordinator - Perks of Skyrim — Nexus 1137 — CORE perks, 469
337. Ordinator - Apocalypse Patch — ID unverified — required
338. Ordinator - Odin Patch — ID unverified — required
339. Odin - Skyrim Magic Overhaul — Nexus 46000 — CORE magic foundation, never Mysticism
340. Apocalypse - Magic of Skyrim — Nexus 1090 — spell pack on Odin
341. More Apocalypse — ID unverified
342. Triumvirate - Mage Archetypes — ID unverified — compatible Enai suite
343. Andromeda - Standing Stones — Nexus 14910 — CORE stones
344. Imperious - Races of Skyrim — Nexus 1315 — CORE races, new game/respec
345. Wintersun - Faiths of Skyrim — ID unverified
346. Sacrosanct - Vampires — ID unverified — one vampire overhaul
347. Growl - Werebeasts — ID unverified — OR Moonlight Tales
348. Thunderchild - Epic Shouts — ID unverified — Ordinator Speech overlap
349. Summermyst - Enchantments — ID unverified — distribution patch
350. Forgotten Magic Redone — ID unverified
351. Arcanum - A New Age of Magic — ID unverified — tune costs vs Odin
352. Kittytail Ancient Blood Magic II — ID unverified — vampire moveset req
353. Kittytail Storm Calling Magic II — ID unverified — moveset effects
354. Darenii Abyss/Natura/Necrotic packs — ID unverified — selective, moveset reqs
355. Elemental Destruction Magic Redux — ID unverified — Ordinator patch check
356. Lost Grimoire of Skyrim — ID unverified — duplicate check vs Apocalypse
357. Tomebound — ID unverified — Odin duplicate check
358. Witchhunter Spells and Prayers — ID unverified — Wintersun pairing
359. Spellsiphon — ID unverified — optional playstyle change
360. Strange Runes — ID unverified — casting visuals
361. Immersive Spell Learning DEST — ID unverified — one spell-learning overhaul
362. Ordinator perk-point addon — ID unverified — balance for 469 perks
363. Skill Uncapper + Ordinator config — ID unverified — DLL check 1.7.104
364. Custom Skills Framework — ID unverified — only if required
365. Complete Alchemy and Cooking Overhaul — ID unverified — Ordinator patch, ingredient patches
366. Ordinator - CACO Patch — ID unverified — required with CACO
367. Ocato's Recital addons — ID unverified — script load check
368. Ordinator - Beyond Skyrim Bruma Patch — ID unverified — if Bruma installed
369. Summermyst distribution patch — ID unverified — SkyPatcher/bashed
370. Colorful Magic — ID unverified — optional, flashy/OP warning

### Weapons / armor / clothing / jewelry (stylish, large tranche) (40)

371. Weapons Armor Clothing and Clutter Fixes — Nexus 18994 — core fixes, verify 1.7.104, SkyPatched variant if offered
372. Armor and Clothing Extension — Nexus 19002 — SPID patch, 2K
373. Immersive Armors — Nexus 3479 — use replacer ESP route
374. Immersive Armors Replacer ESP + SPID — Nexus 85840 — removes script distribution
375. Immersive Weapons — ID unverified — bashed patch
376. Heavy Armory - New Weapons — ID unverified — Animated Armoury pairing
377. Believable Weapons — ID unverified — WACCF patch
378. aMidianBorn Book of Silence — ID unverified — 2K
379. NordWarUA Vanilla Armor Replacers — ID unverified — ACE/WACCF patches
380. NordWarUA Armor Variants — ID unverified — OWL patches
381. Common Clothes and Armors — ID unverified — SPID/OWL patch
382. Elaborate Textiles — ID unverified — one primary clothing retexture
383. Rustic Clothing — ID unverified — partial overwrite vs Elaborate
384. Winter is Coming - Cloaks — Nexus 4933 — survival overlap
385. Cloaks of Skyrim — ID unverified — one cloak distribution
386. Bandolier - Bags and Pouches — ID unverified — Ordinator carry balance
387. Wearable Lanterns — ID unverified — CS light limits
388. JaySuS Swords — ID unverified — distribution patch
389. Billyro Weapons compilation — ID unverified — Animated Armoury types
390. Weapons of the Third Era — ID unverified — distribution patch
391. Lore Weapon Expansion — ID unverified — bashed patch
392. Skyrim Weapons Expansion — ID unverified — OWL patch
393. Reforging - To the Masses — ID unverified — OWL patch
394. Armor Variants Expansion — ID unverified — OWL patch
395. Royal Armory - New Artifacts — ID unverified — Unique Uniques overlap
396. Unique Uniques — ID unverified — WACCF/Zim patch
397. Zim's Immersive Artifacts — ID unverified — OR Reliquary, one primary
398. Konahrik's Accoutrements — ID unverified — mask overlap
399. Lost Relics of Skyrim — ID unverified
400. The Gifts of Akatosh — ID unverified — balance vs Ordinator Smithing
401. Gemling Queen Jewelry — ID unverified — one jewelry replacer
402. JS Jewelry / Jewels of the Nord — ID unverified — partial overwrite
403. Left Hand Rings Modified — ID unverified — Imperious patch
404. Open World Loot — ID unverified — distribution overhaul, many patches, bashed
405. OBIS Bandits gear integration — ID unverified — OWL patch
406. Haugbui - Draugr Overhaul & Ancient Nord Armory — ID unverified — OWL patch
407. Craftable Everything — ID unverified — Ordinator Smithing gating
408. SPID gear distribution configs — ID unverified — ACE outfit conflicts
409. BodySlide CBBE/HIMBO refits — ID unverified — chosen body only, 2K
410. Practical Pirate Outfit / Cutlasses — ID unverified — OWL patches

### Quests / new lands / location density (fill the damn map) (45)

411. Beyond Skyrim: Bruma SE — Nexus 10917 — 2.0, needs Assets, old DLC patch forbidden, submod 2.0 check
412. Beyond Skyrim: Assets — ID unverified — BSAssets.esm before BSHeartland
413. Wyrmstooth — Nexus 45565 — ESM, LOTD patch
414. Falskaar — Nexus 2057 — 20-30h land, LOTD patch
415. VIGILANT SE — Nexus 11849 — Dawnguard/Dragonborn/SKSE/Fuz/PapyrusUtil
416. VIGILANT Voiced English Addon — ID unverified — version match exact
417. GLEN-MORIL SE — Nexus 32998 — pre-alpha unfinished, optional separate save
418. GLEN-MORIL English Translation — Nexus 33146 — version match exact
419. Unslaad SE — Nexus 11789 — after Vigilant
420. Unslaad Voiced English Addon — ID unverified — version match
421. DAc0da — ID unverified — Vicn prologue, translation match
422. Legacy of the Dragonborn SSE — Nexus 11802 — best new save, PAWEL tracking incomplete warning
423. LOTD Official Patches — Nexus 30980 — rerun FOMOD after supported adds
424. LOTD Creation Club Patches (free four only) — ID unverified — paid CC selections EXCLUDE
425. Beyond Reach — ID unverified — grim High Rock, separate saves, LOTD patch
426. Clockwork — ID unverified — Dwemer castle/home, lighting patches
427. The Forgotten City — ID unverified — low conflict
428. Moonpath to Elsweyr SSE — ID unverified — modern fixes, landscape check
429. Moon and Star — ID unverified — low conflict
430. Helgen Reborn — ID unverified — PAWEL stage check
431. Undeath Remastered — ID unverified — one lich overhaul
432. The Wheels of Lull - Unwound Edition — ID unverified — maintained version only
433. The Brotherhood of Old — ID unverified — DB sequel, PAWEL fit check
434. The Gray Cowl of Nocturnal SE — ID unverified — map/LOTD patches, one version
435. Midwood Isle — ID unverified — LOTD/map check
436. Chanterelle — ID unverified — huge wilderness, alternative large land, ref load
437. Land of Vominheim SE — Nexus 31472 — verify masters, new save v3
438. Sirenroot: Deluge of Deceit — ID unverified — compact dungeon
439. Death Consumes All — ID unverified — disease/survival patches
440. Carved Brink — ID unverified — Peryite realm
441. Project AHO — ID unverified — lighting/LOTD patches
442. Darkend — ID unverified — Souls island, verify 1.7.104 fixes
443. Interesting NPCs quests (3DNPC) — ID unverified — counted NPC section too, install once
444. Inigo — ID unverified — voiced follower quest
445. Lucien — ID unverified — voiced follower, quest patches
446. Khajiit Will Follow — ID unverified — follower framework check
447. Missives — ID unverified — radiant boards, worldspace addons
448. The Choice Is Yours — ID unverified — new quest starts
449. Cutting Room Floor — ID unverified — LOTD patch, PAWEL triggers check
450. Skyrim Extended Cut - Saints and Seducers — ID unverified — free CC expansion, verify masters
451. The Second Great War — ID unverified — Civil War outcome check PAWEL
452. Warden of the Coast — ID unverified — LOTD support check
453. The Tools of Kagrenac — ID unverified — LOTD patches
454. Konahrik's Accoutrements quest — ID unverified — install once with gear entry
455. Location/POI density: new dungeons & settlements bundle — ID unverified — Schlitzohr villages + Environs + Ryn farms counted cities; add POI mods per tranche test

### Immersion / survival / economy / crafting / housing (25)

456. SunHelm Survival and Needs — ID unverified — one needs system, no CC Survival stack
457. Campfire — ID unverified — CC Survival heat patch check
458. Frostfall — ID unverified — Campfire req, one cold system
459. Wet and Cold SE (immersion) — Nexus 644 — install once, counted lighting
460. Hunterborn SE — ID unverified — needs/creature patches
461. Complete Crafting Overhaul Remastered — ID unverified — LOTD patch, WACCF discipline
462. Trade and Barter — ID unverified — one economy core
463. Scarcity SE — ID unverified — bashed patch
464. Exchange Currency SE — ID unverified — LOTD patch
465. Coins of Tamriel SSE — ID unverified — LOTD Treasury patch
466. Realistic Room Rental Enhanced — ID unverified — inn patches
467. Keep It Clean - Bathing — ID unverified — LOTD patch
468. Dirt and Blood — ID unverified — visual layer
469. Hearthfire Extended — ID unverified — PAWEL built homes check
470. Hearthfire Multiple Adoptions — ID unverified — home patches
471. Blackthorn Buildable Town — ID unverified — landscape patches
472. Heljarchen Farm — ID unverified — economy/landscape
473. Windstad Mine — ID unverified — economy/landscape
474. Elysium Estate — ID unverified — lighting/adoption patches
475. Leaf Rest — ID unverified — adoption/lighting patches
476. General Stores — ID unverified — only if homes require
477. Ars Metallica — ID unverified — CCOR overlap check
478. Fishing Extended — ID unverified — free Fishing CC, verify masters
479. Simply Knock SE — ID unverified
480. Lock Overhaul — ID unverified — UI/perk patches

### Audio / music (15)

481. Audio Overhaul for Skyrim SE — Nexus 12466 — Sound Record Distributor + Engine Fixes volume
482. Audio Overhaul - Immersive Sounds Integration — Nexus 36761 — AOS>ISC>integration order
483. Regional Sounds Expansion — ID unverified — after integration
484. Reverb Interior Sounds Expansion — ID unverified — cell patches
485. Acoustic Space Improvement Fixes — ID unverified — AOS recommended
486. Sounds of Skyrim Complete SE — ID unverified — AOS/weather patches, not blind stack
487. Chapter II Jeremy Soule Inspired Music — ID unverified — one music overhaul
488. Celtic Music in Skyrim SE — ID unverified — music record conflicts
489. Dynamic Combat Music — ID unverified — DLL check 1.7.104
490. Quieter Dungeons and Caves — ID unverified — AOS patch check
491. Silence Is Golden — ID unverified — dialogue patch check
492. Thundering Shouts — ID unverified — ISC/AOS load choice
493. Immersive Dragon Sounds — ID unverified — one dragon audio
494. Immersively Voiced Books of Skyrim — ID unverified — large download
495. Guard Dialogue Overhaul SE — ID unverified — city patches

### Patches / merges / generated outputs (final tranche) (16)

496. Bashed Patch (Wrye Bash generated) — ID unverified — leveled lists OWL/gear/creatures
497. Smashed Patch alternative — ID unverified — choose bashed OR smashed route
498. DynDOLOD Output (generated) — ID unverified — LOD for cities/trees/mountains, TexGen first
499. xLODGen Output (generated) — ID unverified — terrain LOD
500. Grass Cache / NGIO cache (generated) — ID unverified — Folkvangr/Skoglendi LOD
501. Pandora Output rerun (generated) — ID unverified — after every behavior change
502. EasyNPC Merge Output (generated) — ID unverified — NPC replacers dark-face prevention
503. LOTD Patch Central rerun — Nexus 30980 — after supported mods final
504. Northern Roads patches final load — Nexus 77386 — near bottom per instructions
505. Lux Patch Hub final selection — Nexus 113002 — only installed, no AE CC
506. Lux Orbis/Via patch final selection — ID unverified — only installed
507. JK/Dawn/Capital/COTN patch final check — ID unverified — load order audit
508. AI Overhaul patches final — ID unverified — JK/COTN/Capital/Northbourne
509. Audio Overhaul quest-land patches — ID unverified — Bruma 2.0 aware only
510. ISC weapon/armor/creature patches — ID unverified — foley for new gear
511. Reference limit audit (ReSaver / script check) — ID unverified — large lands warning, save backup

---
**Total counted entries: 511**

