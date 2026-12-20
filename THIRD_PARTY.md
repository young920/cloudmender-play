# Third-party notices

## Three.js
Three.js and BufferGeometryUtils are vendored from the existing OpenGame kit, MIT License, copyright Three.js authors. Preserve vendor/LICENSE-three.txt. https://github.com/mrdoob/three.js

## Poly Haven assets — CC0
The following freely available assets are bundled locally, with no external runtime requests:
- Leafy Grass by Charlotte Baglioni: https://polyhaven.com/a/leafy_grass — 1K diffuse and OpenGL normal JPEG maps.
- Mossy Rock by Rob Tuytel: https://polyhaven.com/a/mossy_rock — 1K diffuse and OpenGL normal JPEG maps.
- Industrial Sunset (Pure Sky), Jarod Guest / Sergej Majboroda: https://polyhaven.com/a/industrial_sunset_puresky — supplied tonemapped panorama, downsampled to 2560 pixels wide for the game.
Asset license: https://polyhaven.com/license (CC0). Ground and rock color samples are mixed with the authored palette in the game shaders.

## Original content
Original costume meshes/accessories and procedural native-rig animation, scenery geometry, mechanical props, botanical atlas, foliage meshes, grass wind, field notes, puzzles, interface, synthetic score and sound effects are authored for Cloudmender. No assets from The Little Prince: Star Journey are included.

## Spend
No paid generation calls, asset purchases or hosting purchases were made. External asset spend: 0.

## Quaternius native character — CC0
Universal Base Characters, Superhero Male by Quaternius. Original geometry, 65-bone hierarchy and skin weights are preserved; game-specific clothes and accessories are authored over the native skeleton.
- Author and license: https://quaternius.com/packs/universalbasecharacters.html
- Downloaded redistribution: https://github.com/programasweights/avatar/blob/main/public/assets/character.glb
- Redistribution provenance: https://github.com/programasweights/avatar/blob/main/ASSETS.md
- License included at assets/models/QUATERNIUS-LICENSE.txt. No third-party motion clips are included.

## Additional Poly Haven CC0 assets
- Forest Floor: https://polyhaven.com/a/forest_floor — local diffuse and normal maps, blended with grass through the authored path mask.
- Kloofendal 48d Partly Cloudy Pure Sky: https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky — Greg Zaal / Jarod Guest, supplied tonemapped panorama downsampled locally. Active v3 backdrop; prior sunset file retained.

## Quaternius Stylized Nature MegaKit — CC0
Three CommonTree variants and Bush_Common replace the old procedural tree crowns.
- Author/license: https://quaternius.com/packs/stylizednaturemegakit.html (CC0, personally and commercially usable).
- Downloaded redistributions: https://github.com/anshaneja5/skyline-run/tree/main/public/assets/models (tree1.glb, tree2.glb, tree3.glb, bush.glb).
- Redistribution provenance: https://github.com/anshaneja5/skyline-run/blob/main/CREDITS.md — CommonTree 1/2/4 and Bush_Common, optimized and bundled as CC0.
- Preserve assets/models/LICENSE-quaternius.txt. Embedded bark/leaf textures remain inside each GLB. Native geometry and cutout textures are retained, instanced, color-graded and gently wind-displaced.

## Original cottage pass
Cottage plaster/timber structure, curved roof tiles, door planks, shutters, casement frames, flower boxes, chimney and rain barrel; greenhouse casements; rain collector bracket and stone courses; additional shirt sleeves/scarf/collar/patch pockets and native-rig motion changes are authored for this game. No reference-game assets were used. External asset purchase/generation spend remains 0.

## Cloud sanctuary redesign (original content)
The leaf-sail vessel, lofted hull/deck/rigging, glass-seed botanical orrery, moonwell collector, sampled flowing water channel, moonflower lanterns, hanging-letter stands, garden benches/gate, cloud sea, moth wings, cloud whale, garden fragments, seasonal particle atlases and sky gradient are original authored meshes/materials/Canvas textures. No paid media API or reference-game art was used.
The existing Quaternius native character body/skeleton/skin weights remain; its face positions/normals and costume are adapted into an original botanical-poet design with coat/lapels/beret/spectacles/hand-bound journal/staff. Third-party CC0 provenance above remains applicable.
The prior CC0 sky panoramas remain in the source archive, but the active sanctuary sky is an original authored gradient with a crescent and real 3D cloud layers. The existing free wood-grain texture is reused on the vessel and jetty. Leafy ground, forest floor and mossy rock maps remain locally bundled.

## Active playable character v6 — Grab3D teen, CC0
The active runtime actor is now a different native rigged teen asset, replacing the former Quaternius superhero base. The older Quaternius files remain archived/credited but are not imported by world.js.
- Publisher / model: https://grab3d.com/models/characters/teen-character/
- Original direct rigged GLB: https://grab3d.com/dl/teen-character-rigged/teen-character-rigged.glb
- License: https://grab3d.com/dl/teen-character/LICENSE.txt (CC0 1.0 Universal)
- Origin manifest: https://grab3d.com/dl/teen-character/manifest.json
- License copied to assets/models/LICENSE-poet-native.txt. Publisher discloses the original base mesh/textures are AI-assisted (Meshy), cleaned/scaled/textured in Blender. This is an already-published free asset; no new paid generation was requested.
Processing: glTF Transform CLI 4.5.1 simplification from 300000 to 83992 triangles at ratio .28 / error .0008, retaining native 24-bone skin, embedded PBR face/hair textures and walk/run animation clips; 4935320-byte GLB stored at assets/models/poet-native.glb. Original footwear/lower clothed body surfaces hidden by triangle filtering; original remaining native weights unchanged. Authored skinned short cape/trousers/waistband and rigid boot/journal/collar/scarf details are original. Custom idle animation and native walk crossfade are authored integration. No bounding-box skinning or old-body mesh reuse.

## Active tailored outfit v7
The approved Grab3D CC0 face, curls, native 24-bone skin and walk/run clips remain the foundation. The active world imports src/poet-tailored.js and a complete Blender-exported actor assets/models/poet-v7-dressed.glb. The earlier v6 cape/scarf runtime is archived.
New continuous ivory shirt, set-in jacket sleeves/body, lapels/collar, pockets, cuffs, trousers, leather ankle boots, journal satchel and botanical pin are original authored geometry/materials. Blender 5.3.1 (bpy, GPL tool, not included in runtime) was used locally; twill maps are original NumPy-generated images. Shoulder/waist/cuff pinned cloth simulation was baked into the rest mesh, then garments were skinned to the existing bones. There is no runtime cloth solver. A native imagegen outfit concept is stored under design/character/poet-outfit-v7-turnaround.png as a design reference, not gameplay or a 3D asset. No external paid image-to-3D API was called.
Authoring source: tools/tailor_v7.py and design/character/v7-source/cloud-poet-tailored-v7.blend. Lossless PNG-to-WebP conversion preserves the original JPEG face textures. Runtime 6737544 bytes / 130494 triangles / 24 bones / 8 opaque material batches.

## Active v8 penetration repair
The actor now loads assets/models/poet-v8-dressed.glb. Same Grab3D CC0 approved face/hair and 24 native bones/walk/run as above. Jacket shoulder/body/sleeves and trouser leg/rise surfaces are voxel fused and reduced locally in Blender; disconnected fragments removed and mesh data validated. Shirt shell is recessed; jacket trim shares jacket weights. Journal placement and model-space arm swing reserve clearance. Boot shaft blends native leg/foot weights. Original authored garments remain original work; the base license and native texture credits are unchanged. Source: tools/tailor_v8.py, tools/check_v8_clearance.py, design/character/v8-source/cloud-poet-tailored-v8.blend. No new paid or free generation calls were made in this repair.


## Active playable character v10 — Snow male body, CC BY 4.0 + Grab3D face, CC0
The current actor is `assets/models/poet-v10-snow.glb`, generated by `tools/adopt_snow_v10.py`. It keeps the approved Grab3D CC0 face and curls, and replaces the previous custom outfit/body with Blender Studio Snow’s authored male body, shirt, trousers, shoes, and skin weights. The shirt/pants colors are adjusted for the meadow palette; Snow walk/run clips are retargeted to the game rig.
- Snow Rig source and credit: https://studio.blender.org/characters/snow/v4/ — credit “Snow Rig (CC) Blender Foundation | studio.blender.org”; CC BY 4.0. See `assets/models/LICENSE-snow-body.txt`.
- Face/hair source and CC0/AI-assisted origin: see `assets/models/LICENSE-poet-native.txt`.
- No paid model/image API, purchases, or new generation calls.

This v10 entry supersedes the v8/v9 actor as the current integration. Remaining polish: collar/neck join has a small visible seam in close portrait, and Snow’s authored shirt/trousers remain a casual outfit rather than a storybook costume.


## Current actor v11
The active actor is poet-v11-reference.glb. It restores the Grab3D CC0 male teen’s original face, neck, body proportions, skeleton and walk/run clips with original authored garments based on the approved turnaround. Snow and Spring are archived experiments. Source: tools/tailor_v11.py. No new paid generation or asset purchases.


## Active actor v12
poet-v12-fit.glb supersedes v11. Same Grab3D CC0 male teen source and original clothing. Original flower brooch, fitted trouser pelvis and repositioned journal satchel. Source tools/tailor_v12.py. No new generation/purchases.

## Playable postal courier

The current poet-postman.glb combines the Grab3D CC0 teen upper body and native animation with tailored trousers and shoes adapted from Snow Rig (CC) Blender Foundation | studio.blender.org, CC BY 4.0. Adaptations include rest-pose fitting, skin weights, fabric and leather recolouring. The waistcoat finish, collar, postal pouch, sling and pin were made for this game. See assets/models/LICENSE-snow-body.txt and assets/models/LICENSE-poet-native.txt.

## Turnaround costume

The playable poet-turnaround.glb retains the Grab3D CC0 head, hands, skeleton and gait, with refitted Snow trousers (CC BY 4.0, Snow Rig (CC) Blender Foundation | studio.blender.org). The jacket, sleeves, collar, boots and bag were constructed for this adaptation using the approved game design sheet. See assets/models/LICENSE-snow-body.txt and assets/models/LICENSE-poet-native.txt.
