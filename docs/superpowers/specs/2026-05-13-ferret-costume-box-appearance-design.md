# Ferret Costume Box Appearance Design

Date: 2026-05-13

## Summary

Upgrade Winston 2.0 across three visible areas at once: better-fitting
accessories, more loose mix-and-match costume variety, and a more polished
natural-ferret presentation. The direction is "Costume Box": bold, readable
accessory silhouettes that can be combined freely, sitting on a realistic
ferret in a cleaner scene.

The implementation should build on the existing six-slot wardrobe system rather
than replacing it. New accessories should be GLB-first using CC0 or clearly
credited assets, with procedural Three.js pieces as a backup when precise fit
matters more than imported mesh detail.

## Approved Direction

- Improve all three areas: accessory fit, accessory variety, and overall
  appearance.
- Lead visually with Costume Box: playful loose mix-and-match pieces instead of
  strict themed outfit sets.
- Keep the ferret itself natural rather than cartoon-stylized.
- Prefer CC0 or credited GLB accessories; use procedural Three.js pieces as a
  backup for tight-fit items.
- Preserve the current static ferret GLB and current six-slot wardrobe model.

## Current Project Context

The app is a Vite + React + TypeScript 3D ferret dress-up experience using
Three.js, React Three Fiber, drei, Zustand, and Vitest. The current wardrobe
system already has:

- Static ferret rendering in `src/ferret/FerretModel.tsx` and
  `src/ferret/FerretRig.tsx`.
- Static scene-space wardrobe anchors in `src/wardrobe/anchors.ts`.
- A typed wardrobe registry in `src/wardrobe/registry.ts`.
- A unified renderer for procedural and GLB-backed items in
  `src/wardrobe/WardrobeItem.tsx`.
- A player-facing wardrobe panel in `src/ui/WardrobePanel.tsx`.
- Existing accessory GLBs under `public/models/accessories/`.

Current local dirty files must be preserved and treated as user work unless
their changes are directly incorporated into this feature:

- `src/accessories/body/Cape.tsx`
- `src/accessories/neck/Collar.tsx`
- `src/accessories/neck/Scarf.tsx`
- `src/environments/Beach.tsx`

The dirty accessory edits already point in a useful direction: cape, collar,
and scarf need to fit the static GLB ferret better than the older procedural-rig
assumptions allowed.

## Visual Design

The ferret should remain the believable focal point. Appearance improvements
should come from:

- Warmer, clearer lighting and shadows.
- Better camera framing around the default ferret pose.
- Accessory transforms tuned to the measured static anchors.
- GLB material handling that preserves shadows and avoids dull imported meshes.
- Scene polish that supports the ferret without turning the app into a landing
  page or decorative showcase.

The wardrobe should feel like a box of costume pieces. Items should be visually
legible from the default camera and from front, side, and three-quarter views.
Loose combinations are expected and desirable: a visor with a crown, slippers
with a jetpack, or a scarf with pirate pieces should look intentionally playful.

## Wardrobe Scope

Keep the existing six slots:

- `head`: hats, helmets, crowns, dramatic top silhouettes.
- `face`: glasses, visors, masks, monocle-like pieces.
- `neck`: collar, scarf, bandana, bowtie, small charms.
- `body`: sweaters, chest pieces, toy/costume objects.
- `back`: cape, wings, backpack, jetpack-style pieces.
- `feet`: socks, boots, slippers across all four foot anchors.

The first implementation pass should improve current pieces and add a curated
batch of new options. The exact count depends on asset fit, but the target is
enough added variety that random outfits feel noticeably richer without
overloading the panel.

## Asset Strategy

Use a GLB-first asset intake flow:

1. Choose candidate assets from sources with suitable license terms.
2. Confirm source URL, license, attribution requirements, and download format.
3. Inspect accepted candidates for file size, meshes, materials, textures, and
   bounding box.
4. Reject assets that are too heavy, hard to fit, visually inconsistent, or
   license-ambiguous.
5. Place accepted GLBs under `public/models/accessories/`.
6. Add source/license metadata to `src/wardrobe/registry.ts`.
7. Add or update credits in `public/models/accessories/CREDITS.md`.
8. Tune transforms in the wardrobe registry and verify in browser.

Preferred source families:

- Kenney assets, because Kenney states game assets on its asset pages are CC0
  and attribution is not required:
  https://kenney.nl/support
- Quaternius packs, especially modular costume parts with glTF and CC0
  licensing:
  https://quaternius.com/packs/modularcharacteroutfitsfantasy.html
- Khronos glTF Sample Assets only on a per-asset basis, because the repository
  shows license information per model and each model directory must be checked:
  https://github.com/KhronosGroup/glTF-Sample-Assets

Procedural Three.js remains the fallback for:

- Neckwear that must wrap the ferret cleanly.
- Feet items that render across four small anchors.
- Any bold silhouette that would be faster and cleaner to model procedurally
  than to force-fit from an imported asset.

## Implementation Boundaries

Primary files likely to change:

- `src/wardrobe/registry.ts`: add accepted items, metadata, tags, and tuned
  transforms.
- `src/wardrobe/procedural.tsx`: add mappings for the accepted procedural
  backup pieces.
- `src/wardrobe/WardrobeItem.tsx`: improve GLB loading/material handling only
  if required for imported assets.
- `src/accessories/body/Cape.tsx`: preserve and refine the current better-fit
  cape direction.
- `src/accessories/neck/Collar.tsx`: preserve and refine the rotated collar fit.
- `src/accessories/neck/Scarf.tsx`: preserve and refine the shorter, fitted
  scarf direction.
- `src/accessories/feet/*`: tune foot items if browser verification shows
  visible floating or clipping.
- `src/environments/*` or `src/scene/Scene.tsx`: improve lighting, shadows, or
  scene framing where it benefits the natural-ferret presentation.
- `src/ui/WardrobePanel.tsx` and `src/index.css`: small label/layout polish only
  if needed to make the expanded wardrobe easy to scan.
- `public/models/accessories/*` and
  `public/models/accessories/CREDITS.md`: accepted GLB files and credits.

Avoid broad rewrites of save/load behavior, rig tests, environment architecture,
or the base ferret GLB. The static model constraint remains in force.

## Data And Rendering

The existing registry shape remains the public contract. Every item must keep:

- Unique `id`.
- Player-facing `label`.
- Slot and anchor-compatible transform.
- Renderer type: `procedural` or `glb`.
- Source metadata with name, URL, license, and attribution where required.
- Tags that help the wardrobe tile communicate style quickly.

GLB items should be cloned before rendering, cast and receive shadows where
appropriate, and stay under the existing Suspense boundary. If a GLB fails to
load, the rest of the scene should remain interactive.

Procedural items should use simple Three.js geometry with tuned dimensions and
materials. They should be used deliberately, not as a fallback for unverified
assets.

## Appearance Improvements

Scene polish should be functional rather than decorative. Candidate changes:

- Adjust the default camera target or distance so the ferret and wardrobe read
  clearly on first load.
- Improve key/fill/ambient lighting balance.
- Ensure accessories cast useful shadows.
- Make material roughness/metalness choices more intentional for costume pieces.
- Keep the environment calm enough that bold accessories are not visually lost.

The natural ferret texture should remain recognizable. Do not replace it with a
cartoon recolor in this pass.

## Testing And Verification

Automated tests should cover the areas most likely to regress:

- Registry item ids remain unique.
- All items reference valid slots and anchors.
- GLB asset paths exist under `public/models/accessories/`.
- Source metadata is present for every item.
- CC-BY or other attribution-requiring items include attribution.
- Procedural component names resolve through the procedural registry.
- Existing save/load and wardrobe tests continue to pass.

Verification commands:

```bash
npm test
npm run build
```

Browser verification:

- Start the Vite dev server.
- Check at least five loose mixed outfits, not only matched themes.
- Inspect front, side, and three-quarter camera angles.
- Confirm cape, collar, scarf, and feet items do not visibly float or clip in
  default view.
- Confirm new GLB items render with shadows/materials and do not dominate the
  natural ferret.
- Save and load one mixed outfit.

## Acceptance Criteria

- The app has visibly better accessory fit for the existing cape/collar/scarf
  family.
- The wardrobe includes a curated new GLB-backed accessory batch with accurate
  source and license metadata.
- Procedural backup items are used where they fit the ferret better than GLB
  imports.
- The ferret presentation reads as natural, with improved lighting/framing.
- Loose mix-and-match outfits look intentional and playful.
- No existing saved-look compatibility is broken.
- `npm test` passes.
- `npm run build` passes.
- Browser verification confirms several mixed outfits from multiple angles.

## Non-Goals

- Do not rig, skin, or replace the base ferret model.
- Do not add cloth simulation or physics.
- Do not add user-uploaded accessories.
- Do not build screenshot/export workflows.
- Do not convert the app into a marketing landing page.
- Do not introduce backend storage.
