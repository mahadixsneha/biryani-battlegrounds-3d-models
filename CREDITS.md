# Credits — free game assets (Bangladesh battle royale)

Collected 2026-12-25. Sources in order: Poly Haven, ambientCG, Sketchfab (Downloadable), Quaternius.
License rule: CC0 preferred, CC-BY allowed; NC/ND/SA/editorial/personal/unclear rejected.
Existing Meshy GLBs in repo root are user-supplied, untouched.

# Texture & Sky Credits

All assets sourced from Poly Haven (first source in order; ambientCG not needed). Poly Haven assets are CC0 (https://polyhaven.com/license). Textures are 1K (1024×1024) seamless PBR sets: color/diffuse (`*_diff*`/`*_diffuse*`), OpenGL normal (`*_nor_gl_*`), roughness (`*_rough_*`). Sky is a 2K (2048×1024) Radiance HDR.

| path | title | author | source URL | license |
|---|---|---|---|---|
| textures/grass/ | Grass Ground | Charlotte Baglioni | https://polyhaven.com/a/grass_ground | CC0 |
| textures/mud/ | Brown Mud | Rob Tuytel | https://polyhaven.com/a/brown_mud | CC0 |
| textures/sand/ | Dense Sand | Dimitrios Savva | https://polyhaven.com/a/dense_sand | CC0 |
| textures/asphalt/ | Asphalt 02 | Rob Tuytel | https://polyhaven.com/a/asphalt_02 | CC0 |
| textures/brick/ | Brick Wall 001 | Rob Tuytel, Dimitrios Savva | https://polyhaven.com/a/brick_wall_001 | CC0 |
| textures/old-plaster/ | Worn Plaster Wall | Dimitrios Savva | https://polyhaven.com/a/worn_plaster_wall | CC0 |
| textures/rusty-corrugated-tin/ | Rusty Corrugated Iron | Charlotte Baglioni | https://polyhaven.com/a/rusty_corrugated_iron | CC0 |
| textures/wood-planks/ | Brown Planks 03 | Rob Tuytel | https://polyhaven.com/a/brown_planks_03 | CC0 |
| textures/tree-bark/ | Bark Brown 01 | Rob Tuytel | https://polyhaven.com/a/bark_brown_01 | CC0 |
| textures/sky/ | Kloofendal 43d Clear (Pure Sky) | Greg Zaal | https://polyhaven.com/a/kloofendal_43d_clear_puresky | CC0 |

## MISSING

None — all requested textures and the sky HDRI were found.


# Model credits

Collected 2026-12-25 from Poly Haven only (see Quaternius note below). All files are
glTF 2.0 (`.gltf` + `.bin` + `textures/` kept together in each asset folder),
2k textures, verified by Python parse: valid glTF, all buffer/image dependencies
present, triangles and total folder size as listed. Nothing was pushed.

| path | title | author | source URL | license |
|---|---|---|---|---|
| models/props/wooden-crate-01/wooden_crate_01_2k.gltf | Wooden Crate 01 | James Ray Cock | https://polyhaven.com/a/wooden_crate_01 | CC0 |
| models/props/barrel-03/barrel_03_2k.gltf | Barrel 03 | Serhii Khromov | https://polyhaven.com/a/barrel_03 | CC0 |
| models/props/painted-wooden-bench/painted_wooden_bench_2k.gltf | Painted Wooden Bench | Kirill Sannikov | https://polyhaven.com/a/painted_wooden_bench | CC0 |
| models/nature/shrub-03-bush/shrub_03_2k.gltf | Shrub 03 | Rico Cilliers | https://polyhaven.com/a/shrub_03 | CC0 |
| models/nature/grass-medium-02-clump/grass_medium_02_2k.gltf | Grass Medium 02 | Rico Cilliers | https://polyhaven.com/a/grass_medium_02 | CC0 |
| models/nature/rock-07/rock_07_2k.gltf | Rock 07 | Jenelle van Heerden | https://polyhaven.com/a/rock_07 | CC0 |
| models/nature/rock-09/rock_09_2k.gltf | Rock 09 | Jenelle van Heerden | https://polyhaven.com/a/rock_09 | CC0 |

Poly Haven license page: https://polyhaven.com/license — all assets CC0.

## Verification (parsed from the downloaded glTF)

| path | triangles | total size (folder, incl. textures) |
|---|---:|---:|
| models/props/wooden-crate-01/ | 6,576 | 8,285,970 bytes (7.90 MiB) |
| models/props/barrel-03/ | 1,473 | 2,081,257 bytes (1.98 MiB) |
| models/props/painted-wooden-bench/ | 630 | 7,994,757 bytes (7.62 MiB) |
| models/nature/shrub-03-bush/ | 8,287 | 4,497,722 bytes (4.29 MiB) |
| models/nature/grass-medium-02-clump/ | 7,842 | 1,789,378 bytes (1.71 MiB) |
| models/nature/rock-07/ | 14,844 | 6,310,908 bytes (6.02 MiB) |
| models/nature/rock-09/ | 12,416 | 5,820,522 bytes (5.55 MiB) |

Notes:
- All are under 50k triangles and 20 MB. Download MD5s matched the Poly Haven API.
- Shrub 03 is a low shrub patch (4 clumps in a row, ~1.45 m wide, ~0.4 m tall).
- Rock 07 / Rock 09 are small stones at native scale (~0.32 m / ~0.15 m long);
  scale up in-engine for boulders.
- Grass Medium 02 material is alpha-BLEND but Poly Haven's glTF diffuse is a JPG
  (no alpha channel); check card edges in-engine.

## Missing (not collected — no substitute taken)

- Buildings: old South Asian house x2, tin-roof village hut x2, tea stall,
  market stall x2, mosque, school, hospital, railway station — Poly Haven has
  no such models (only facades/fort/fire-escape, all non-matching and mostly
  over the triangle limit).
- Vehicles: wooden boat, rickshaw, train carriage — Poly Haven has no rickshaw
  or train; its watercraft are Dutch sailing ships / a colonial pinnace
  (69k–184k tris, not a village wooden boat).
- Nature: mango/broadleaf tree x2, coconut palm, banana plant — Poly Haven has
  no palm or banana plant; broadleaf trees (Jacaranda, Tree Small, Island Tree)
  are hundreds of thousands to millions of triangles and their glTF `.bin`
  alone is 40–208 MB, far over both limits.
- Props: sandbags (no model; a cement bag is not a sandbag), fence
  (Modular Chainlink Fence is 89,232 tris as a set), electric pole
  (Modular Electricity Poles is 200,610 tris as a set; a street lamp is not an
  electric pole).

## Quaternius — nothing taken

- Relevant older packs (Ultimate Nature, Modular Train, Ships, Farm Buildings,
  Ultimate Buildings, Modular Streets) ship FBX/OBJ/Blend only, no glTF, and
  are flat-colour stylized low-poly, not realistic.
- glTF MegaKits (Stylized Nature = Ghibli-inspired, Medieval Village,
  Downtown City = Boston/NYC) are stylized, do not match the wanted South
  Asian items, only a portion is free, and the free part downloads via
  itch.io, not quaternius.com directly.
- Ultimate Stylized Nature (glTF) preview is cartoon-stylized, not realistic.
- License: https://quaternius.com/license.html now shows "Quaternius Asset
  License (QAL) v1.0" (updated 2026-08-28), which forbids redistributing the
  assets themselves — it is not CC0, so it fails the CC0-only rule regardless
  of older pack pages still mentioning CC0.


## Sketchfab / ambientCG — login stop + shortlist

Sketchfab download requires login (401 without auth) — stopped, not bypassed. Candidates below are NOT in repo.
ambientCG has no wanted GLB/glTF models (34 models, food scans + stump, OBJ only).

# CREDITS-sketchfab

Checked 2026-12-25. Staging only, not pushed.

## Downloaded

None. No GLB/glTF was downloaded from Sketchfab or ambientCG for the wanted list (see Login stop / ambientCG below).

## Login stop — Sketchfab

- Search/metadata API works without login: `GET https://api.sketchfab.com/v3/search?type=models&q=...&downloadable=true&license=cc0|by` and `GET /v3/models/{uid}` returned 200 with license/author/downloadable flag.
- Download API without login: `GET https://api.sketchfab.com/v3/models/3beb064c1ae841c5beb556b5aa267036/download` -> **401** `{"detail":"Authentication credentials were not provided."}` (also 401 on two earlier test models).
- Per task: STOP that source for downloading, no login/CAPTCHA bypass, no browser login. All wanted items below are therefore **MISSING-via-sketchfab** until a logged-in Sketchfab account / API token is provided by the user, or another source fills them.
- Filters used: downloadable=true only, license=cc0 or license=by only. NC/ND/SA/editorial/personal/unclear rejected by filter; brand/ripped-looking hits (e.g. Sleeping Dogs, Half-Life Alyx, Bombardier, Hollow Knight, Tanjiro) excluded from shortlist even when CC-BY.

## ambientCG

- API: `GET https://ambientcg.com/api/v2/full_json?limit=250&offset=N&sort=Alphabet` scanned all **2975** assets: Material 2075, HDRI 441, Substance 214, Decal 127, Atlas 61, **3DModel 34**, PlainTexture 9, Brush 5, Terrain 5, HDRIElement 4. Note: `type=3DModel` param was ignored by the API (searchQuery.dataType=[]), so full scan + dataType filter was used.
- All 34 3DModels are food/scans: 3DApple001-003, 3DAvocado001, 3DBread001-013, 3DCake001, 3DCookie001-002, 3DCucumber001, 3DKiwi001, 3DLemon001, 3DMango001, 3DMelon001, 3DPastry001-003, 3DPear001-004, 3DStick001, 3DTreeStump001. None match the wanted buildings/vehicles/nature/props (tree stump is closest, not a tree).
- License: all ambientCG assets CC0 1.0 (https://docs.ambientcg.com/license/). Direct download works without login — verified with 3DTreeStump001_LQ-1K-JPG.zip (7,439,168 bytes, sha256 d9c4951f404c3dc44d5b6d602a8f5d015cf303eec01fa618df9040122f48fade) — but zip contains .obj/.mtl/.blend/.usdc + JPG maps, **no GLB/glTF**, and it is off-list, so it was removed and not staged.
- Keyword checks (q=crate/barrel = 0; house/boat/bench/tree/rock hits were Materials/HDRIs, not models).

## MISSING-via-sketchfab candidates (path | title | author | URL | license)

Candidates verified via model endpoint (isDownloadable=true, license slug cc0/by). NOT downloaded — path is MISSING, not a local file. Face count in notes for size triage; download size unknown until logged in, must re-check <20MB at download time.

| path | title | author | URL | license |
|---|---|---|---|---|
| MISSING-via-sketchfab [old South Asian house x2; faces=35565] | Indian House Old | bhagathartworks | https://sketchfab.com/3d-models/indian-house-old-3beb064c1ae841c5beb556b5aa267036 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [old South Asian house x2; faces=1930] | indian house - gameasset | nayan pachori | https://sketchfab.com/3d-models/indian-house-gameasset-3f2b22855bd14cbf877b1ab5f6689582 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [old South Asian house x2 (alt); faces=4116] | Village House For Game | Kabir1573 | https://sketchfab.com/3d-models/village-house-for-game-f6339e50009b4f0fb1eaffcfdaf3e27f | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [tin-roof hut x2 (no exact tin-roof found); faces=1699] | Caretaker shack | Yury Misiyuk | https://sketchfab.com/3d-models/caretaker-shack-ca47bd3814be4da4b9689d0fd14ae184 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [tin-roof hut x2 (no exact tin-roof found); faces=1456] | Old Shack | Myjato | https://sketchfab.com/3d-models/old-shack-4698d6d9b2c444dca5cc78637e0dfd90 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [tin-roof hut (BD village scene alt); faces=72012] | Low-Poly Traditional Bangladeshi Village | Sahl Ahmed | https://sketchfab.com/3d-models/low-poly-traditional-bangladeshi-village-d0d381dedb5a4d3eadb37c70c8fbe769 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [tea stall; faces=7008] | Tea_stall | ProfoundTray1711 | https://sketchfab.com/3d-models/tea-stall-35bf0cfdd2e542ac9bfcfffba57194af | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [market stall x2; faces=29976] | Medieval Merchant Stall | Stuffin3D.com | https://sketchfab.com/3d-models/medieval-merchant-stall-e08f3aec36684e7dbfdde2cfd8efc391 | CC0 1.0 (CC0 Public Domain) |
| MISSING-via-sketchfab [market stall x2; faces=3689] | Vietnamese Meat Market stall | Khoa Nguyen | https://sketchfab.com/3d-models/vietnamese-meat-market-stall-0cd04f3c727347d9899b52b9b88be871 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [mosque; faces=35196] | Stylized Mosque | ChrisCLP | https://sketchfab.com/3d-models/stylized-mosque-f18722b66d1e459b94e189fb3f41781f | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [mosque (Bagerhat, 1.1M faces); faces=1099632] | Nine Dome Mosque - Mosque City of Bagerhat | Vasilis Haroupas | https://sketchfab.com/3d-models/nine-dome-mosque-mosque-city-of-bagerhat-d28f84d723d64826a491e451afb6b886 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [school; faces=20580] | school building | swjeta | https://sketchfab.com/3d-models/school-building-d34ac09a3ca544df999485c4b311abcc | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [hospital; faces=7018] | Hospital building | pixelvoxeltrulala | https://sketchfab.com/3d-models/hospital-building-e388c25483e0403384bcb2a14d0a3b36 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [railway station; faces=7744] | Train Station - Nieborowice, Poland | Balaclava3DStudio | https://sketchfab.com/3d-models/train-station-nieborowice-poland-a8c64b5719564007838493cf12960f31 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [railway station (alt); faces=136717] | Victorian Elevated Railway Station | Mailer | https://sketchfab.com/3d-models/victorian-elevated-railway-station-8aa268545efa44938415cc5cbb9e5730 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [wooden boat; faces=46166] | Model of Pak Jute Mill Ltd Jute Boat | Scottish Maritime Museum | https://sketchfab.com/3d-models/model-of-pak-jute-mill-ltd-jute-boat-5b7c03fa21c74489a84c9d2d65a9d5e8 | CC0 1.0 (CC0 Public Domain) |
| MISSING-via-sketchfab [wooden boat (alt); faces=1540] | Wooden Boat | lpfeffer | https://sketchfab.com/3d-models/wooden-boat-77ac6ee9b69e49179279da0fb2560efa | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [rickshaw; faces=125368] | Cycle rickshaw | AryPadli | https://sketchfab.com/3d-models/cycle-rickshaw-704a942b531846bfbbfa067c24d501a5 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [rickshaw (alt); faces=55755] | Rickshaw | Sahjad Gaming Studio | https://sketchfab.com/3d-models/rickshaw-cf0ed3955bea45119ccacde916a6d54a | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [train carriage; faces=16033] | Passenger Car(Rail) | Lyskilde | https://sketchfab.com/3d-models/passenger-carrail-1ec9ef29c1604487a2f498df7e744c88 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [train carriage (alt); faces=5058] | Passenger_train_ | Goodnbad.exe | https://sketchfab.com/3d-models/passenger-train-d25aa4f1978a4ba685401dd06b29ac89 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [tree; faces=29981] | Isolated Low Poly Oak | Stuffin3D.com | https://sketchfab.com/3d-models/isolated-low-poly-oak-77703f60ccf64d21b5fe8f1228409f09 | CC0 1.0 (CC0 Public Domain) |
| MISSING-via-sketchfab [tree (alt); faces=3201] | Tree | DJMaesen | https://sketchfab.com/3d-models/tree-beab28462a14499ebaf3ea88926da55e | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [palm; faces=571] | Palm tree | galaxxxy | https://sketchfab.com/3d-models/palm-tree-95cd1a77789241ee82a960bad5dfe809 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [banana; faces=9380] | Banana Tree (Low Poly) | EmiyaSyahriel | https://sketchfab.com/3d-models/banana-tree-low-poly-97a50ee6d93d4d8cb2c455a64a6d17c2 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [bush; faces=25572] | Mediterranean Bush | Stuffin3D.com | https://sketchfab.com/3d-models/mediterranean-bush-51144ac03b6e47609e70dc84b8ea9738 | CC0 1.0 (CC0 Public Domain) |
| MISSING-via-sketchfab [grass; faces=1910] | Grass patches | DJMaesen | https://sketchfab.com/3d-models/grass-patches-6952780b80594a31aab2dedf7249a47a | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [rock; faces=13728] | Rock | Siesta | https://sketchfab.com/3d-models/rock-b66d5b63deb447299ca3effa904bc789 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [crate; faces=29863] | Medieval Wooden Crate | Stuffin3D.com | https://sketchfab.com/3d-models/medieval-wooden-crate-6a031c602def4fbe9f2c0fd4455f6efa | CC0 1.0 (CC0 Public Domain) |
| MISSING-via-sketchfab [barrel; faces=29907] | Iron-Banded Barrel | Stuffin3D.com | https://sketchfab.com/3d-models/iron-banded-barrel-2183ecb08bf44fe2bff0235fc740aeb8 | CC0 1.0 (CC0 Public Domain) |
| MISSING-via-sketchfab [sandbags; faces=5824] | Sandbags | Evan | https://sketchfab.com/3d-models/sandbags-8cda4370170746d393aa311a7c080c50 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [fence; faces=1060] | Wooden Fence | DmitriyGDS | https://sketchfab.com/3d-models/wooden-fence-43f8b3127fba4800bfc3f36078393e87 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [electric pole; faces=1718] | Electric pole | DJMaesen | https://sketchfab.com/3d-models/electric-pole-19be5e32d7a44fcf8c6eb4f83e17bd25 | CC-BY 4.0 (CC Attribution) |
| MISSING-via-sketchfab [bench; faces=30004] | Worn Medieval Bench | Stuffin3D.com | https://sketchfab.com/3d-models/worn-medieval-bench-25410fde239341a9bed5279b31778855 | CC0 1.0 (CC0 Public Domain) |

## Missing summary

MISSING-via-sketchfab (all wanted): old South Asian house x2, tin-roof hut x2 (no exact tin-roof CC0/CC-BY downloadable found; shack/BD-village alts above), tea stall, market stall x2, mosque, school, hospital, railway station, wooden boat, rickshaw, train carriage, trees, palm, banana, bush, grass, rock, crate, barrel, sandbags, fence, electric pole, bench.

Raw search data: sketchfab-search.json (210 results, 31 queries x cc0/by), sketchfab-shortlist.json (34 verified candidates).

