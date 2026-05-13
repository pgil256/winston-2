# Ferret Costume Box Appearance Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Improve Winston 2.0 with better-fitting accessories, a curated GLB-first mix-and-match costume batch, and a more polished natural-ferret presentation.

**Architecture:** Keep the existing six-slot wardrobe registry and static ferret anchors. Add stronger registry validation, intake a small credited GLB accessory batch, refine procedural pieces where fit is critical, then polish lighting/framing and wardrobe scanability without changing saved-look shape.

**Tech Stack:** Vite, React 18, TypeScript strict mode, three, @react-three/fiber, @react-three/drei, Zustand, Vitest, glTF/GLB assets.

---

## Working Notes

- Approved spec: `docs/superpowers/specs/2026-05-13-ferret-costume-box-appearance-design.md`.
- Use WSL for Node commands from this Windows/Codex environment:

```bash
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'npm test'
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'npm run build'
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'npm run typecheck'
```

- Current dirty files existed before this plan and must not be reverted:
  `src/accessories/body/Cape.tsx`, `src/accessories/neck/Collar.tsx`,
  `src/accessories/neck/Scarf.tsx`, and `src/environments/Beach.tsx`.
- `.claude/` and `.superpowers/` are local/untracked helper directories. Do not
  stage them.
- Commit after each task. Stage only files named by the task.

## File Structure

- Modify `src/wardrobe/registry.test.ts`: strengthen metadata, GLB count, and procedural component coverage.
- Modify `src/wardrobe/procedural.tsx`: export procedural component ids and add accepted backup pieces.
- Modify `src/wardrobe/registry.ts`: add new GLB and procedural item entries, source metadata, tags, and transforms.
- Add GLB files under `public/models/accessories/`: downloaded credited assets with project-specific filenames.
- Modify `public/models/accessories/CREDITS.md`: document every new GLB source and attribution.
- Modify `src/accessories/body/Cape.tsx`: keep and refine the fitted wrap-around cape.
- Modify `src/accessories/neck/Collar.tsx`: keep and refine the static-ferret collar orientation.
- Modify `src/accessories/neck/Scarf.tsx`: keep and refine the shorter fitted scarf.
- Modify `src/accessories/feet/Boots.tsx` and `src/accessories/feet/Socks.tsx`: tune paw/foot scale if browser verification shows floating or clipping.
- Modify `src/wardrobe/WardrobeItem.tsx`: add defensive GLB error handling and material shadow polish if needed by imported assets.
- Modify `src/environments/Studio.tsx` and `src/App.tsx`: improve natural-ferret lighting/framing in the default view.
- Modify `src/ui/WardrobePanel.tsx` and `src/index.css`: small scanability polish for the larger wardrobe.

---

### Task 1: Registry Validation And Procedural Coverage

**Files:**
- Modify: `src/wardrobe/procedural.tsx`
- Modify: `src/wardrobe/registry.test.ts`

- [ ] **Step 1: Export the procedural component ids**

In `src/wardrobe/procedural.tsx`, change the bottom export to include a typed id list:

```ts
export const PROCEDURAL_ACCESSORIES = {
  TopHat,
  PartyHat,
  WitchHat,
  CowboyHat,
  Crown,
  WizardHat,
  PirateHat,
  Sunglasses,
  Eyepatch,
  Bowtie,
  Collar,
  Scarf,
  Sweater,
  Cape,
  Tutu,
  Wings,
  Backpack,
  Socks: ({ bone }) => <Socks bone={bone ?? 'paw_L'} />,
  Boots: ({ bone }) => <Boots bone={bone ?? 'paw_L'} />,
  Slippers,
} satisfies Readonly<Record<string, ComponentType<ProceduralAccessoryProps>>>;

export type ProceduralAccessoryId = keyof typeof PROCEDURAL_ACCESSORIES;

export const PROCEDURAL_ACCESSORY_IDS = Object.keys(PROCEDURAL_ACCESSORIES) as ProceduralAccessoryId[];
```

- [ ] **Step 2: Add failing registry coverage**

In `src/wardrobe/registry.test.ts`, add this import:

```ts
import { PROCEDURAL_ACCESSORY_IDS } from './procedural';
```

Then append these tests inside the `describe('wardrobe registry', () => { ... })` block:

```ts
  it('resolves every procedural component name', () => {
    for (const item of allWardrobeItems) {
      if (item.kind !== 'procedural') continue;
      expect(PROCEDURAL_ACCESSORY_IDS).toContain(item.component);
    }
  });

  it('ships a GLB-backed costume batch beyond the original samples', () => {
    const glbIds = allWardrobeItems.filter((item) => item.kind === 'glb').map((item) => item.id);
    expect(glbIds).toEqual(expect.arrayContaining([
      'khronos-shades',
      'spectrum-charm',
      'clearcoat-shield',
    ]));
    expect(glbIds.length).toBeGreaterThanOrEqual(7);
  });

  it('keeps GLB item filenames project-specific and readable', () => {
    for (const item of allWardrobeItems) {
      if (item.kind !== 'glb') continue;
      expect(item.assetPath).toMatch(/^\/models\/accessories\/[a-z0-9-]+\.glb$/);
    }
  });
```

- [ ] **Step 3: Run the focused registry tests and verify the new tests fail**

Run:

```bash
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'npm test -- src/wardrobe/registry.test.ts'
```

Expected: FAIL because `khronos-shades`, `spectrum-charm`, and `clearcoat-shield` do not exist yet.

- [ ] **Step 4: Commit the failing validation tests**

```bash
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'git add src/wardrobe/procedural.tsx src/wardrobe/registry.test.ts && git commit -m "test: cover costume box wardrobe assets"'
```

---

### Task 2: Curated GLB Accessory Batch

**Files:**
- Add: `public/models/accessories/khronos-shades.glb`
- Add: `public/models/accessories/spectrum-charm.glb`
- Add: `public/models/accessories/clearcoat-shield.glb`
- Modify: `public/models/accessories/CREDITS.md`
- Modify: `src/wardrobe/registry.ts`

- [ ] **Step 1: Download the accepted GLB files**

Run:

```bash
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc '
set -eu
curl -L -o public/models/accessories/khronos-shades.glb https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Assets/main/Models/SunglassesKhronos/glTF-Binary/SunglassesKhronos.glb
curl -L -o public/models/accessories/spectrum-charm.glb https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Assets/main/Models/AnimatedColorsCube/glTF-Binary/AnimatedColorsCube.glb
curl -L -o public/models/accessories/clearcoat-shield.glb https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Assets/main/Models/ClearCoatCarPaint/glTF-Binary/ClearCoatCarPaint.glb
ls -lh public/models/accessories/khronos-shades.glb public/models/accessories/spectrum-charm.glb public/models/accessories/clearcoat-shield.glb
'
```

Expected: all three files exist. Approximate sizes are `khronos-shades.glb` 363 KB, `spectrum-charm.glb` 15 KB, and `clearcoat-shield.glb` 115 KB. If a download fails, stop and retry the same raw GitHub URL in the browser, then place the file at the exact path above.

- [ ] **Step 2: Add source metadata constants**

In `src/wardrobe/registry.ts`, below `KHRONOS_SAMPLE_SOURCES`, add:

```ts
const KHRONOS_COSTUME_SOURCES = {
  sunglassesKhronos: {
    name: 'Khronos glTF Sample Assets - Sunglasses Khronos',
    url: 'https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/SunglassesKhronos',
    license: 'CC-BY-4.0',
    attribution: 'Eric Chadwick for model, textures, and README images; Khronos Group for logo marks',
  },
  animatedColorsCube: {
    name: 'Khronos glTF Sample Assets - Animated Colors Cube',
    url: 'https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/AnimatedColorsCube',
    license: 'CC0',
    attribution: 'Khronos for Everything',
  },
  clearCoatCarPaint: {
    name: 'Khronos glTF Sample Assets - Clear Coat Car Paint',
    url: 'https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/ClearCoatCarPaint',
    license: 'CC0',
    attribution: 'Khronos for Everything',
  },
} as const;
```

- [ ] **Step 3: Add the new GLB wardrobe entries**

In `src/wardrobe/registry.ts`, add these objects to `allWardrobeItems` after the existing face/neck/body GLB entries where they match their slots:

```ts
  {
    id: 'khronos-shades',
    label: 'Khronos Shades',
    slot: 'face',
    kind: 'glb',
    assetPath: '/models/accessories/khronos-shades.glb',
    source: KHRONOS_COSTUME_SOURCES.sunglassesKhronos,
    transform: { anchor: 'faceBridge', position: [0, 0.002, 0.012], rotation: [0, 0, 0], scale: 0.54 },
    tags: ['glb', 'shiny'],
  },
  {
    id: 'spectrum-charm',
    label: 'Spectrum Charm',
    slot: 'neck',
    kind: 'glb',
    assetPath: '/models/accessories/spectrum-charm.glb',
    source: KHRONOS_COSTUME_SOURCES.animatedColorsCube,
    transform: { anchor: 'chestFront', position: [0, -0.032, 0.018], rotation: [0.18, 0.28, 0], scale: 0.034 },
    tags: ['glb', 'colorful'],
  },
  {
    id: 'clearcoat-shield',
    label: 'Clearcoat Shield',
    slot: 'back',
    kind: 'glb',
    assetPath: '/models/accessories/clearcoat-shield.glb',
    source: KHRONOS_COSTUME_SOURCES.clearCoatCarPaint,
    transform: { anchor: 'upperBack', position: [0, -0.004, -0.026], rotation: [0.24, 0, 0], scale: 0.038 },
    tags: ['glb', 'shiny'],
  },
```

- [ ] **Step 4: Update accessory credits**

Append to `public/models/accessories/CREDITS.md`:

```md
## Sunglasses Khronos

- Source: https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/SunglassesKhronos
- License: Creative Commons Attribution 4.0 International
- Credit: Eric Chadwick for model, textures, and README images; Khronos Group for logo marks
- Included file: `khronos-shades.glb`

## Animated Colors Cube

- Source: https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/AnimatedColorsCube
- License: Creative Commons CC0
- Credit: Khronos for Everything
- Included file: `spectrum-charm.glb`

## Clear Coat Car Paint

- Source: https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/ClearCoatCarPaint
- License: Creative Commons CC0
- Credit: Khronos for Everything
- Included file: `clearcoat-shield.glb`
```

- [ ] **Step 5: Run the registry tests and verify they pass**

Run:

```bash
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'npm test -- src/wardrobe/registry.test.ts'
```

Expected: PASS.

- [ ] **Step 6: Commit the GLB batch**

```bash
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'git add src/wardrobe/registry.ts public/models/accessories/khronos-shades.glb public/models/accessories/spectrum-charm.glb public/models/accessories/clearcoat-shield.glb public/models/accessories/CREDITS.md && git commit -m "feat: add costume box glb accessories"'
```

---

### Task 3: Procedural Fit Polish And Backup Pieces

**Files:**
- Modify: `src/accessories/body/Cape.tsx`
- Modify: `src/accessories/neck/Collar.tsx`
- Modify: `src/accessories/neck/Scarf.tsx`
- Modify: `src/accessories/feet/Boots.tsx`
- Modify: `src/accessories/feet/Socks.tsx`
- Modify: `src/wardrobe/procedural.tsx`
- Modify: `src/wardrobe/registry.ts`

- [ ] **Step 1: Add procedural backup component tests through the registry**

In `src/wardrobe/registry.test.ts`, extend the `ships a GLB-backed costume batch beyond the original samples` test by adding a second assertion for backup pieces:

```ts
    const proceduralIds = allWardrobeItems.filter((item) => item.kind === 'procedural').map((item) => item.id);
    expect(proceduralIds).toEqual(expect.arrayContaining([
      'star-glasses',
      'bandana',
      'jetpack',
    ]));
```

Run:

```bash
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'npm test -- src/wardrobe/registry.test.ts'
```

Expected: FAIL because the backup items do not exist yet.

- [ ] **Step 2: Add `StarGlasses`, `Bandana`, and `Jetpack` components**

In `src/wardrobe/procedural.tsx`, add these component functions before `export const PROCEDURAL_ACCESSORIES`:

```tsx
function StarGlasses(): JSX.Element {
  return (
    <group position={[0, 0, 0.018]}>
      {[-0.026, 0.026].map((x) => (
        <group key={x} position={[x, 0, 0]} rotation={[0, 0, Math.PI / 10]}>
          <mesh castShadow>
            <circleGeometry args={[0.023, 5]} />
            <meshStandardMaterial color="#ffd84a" roughness={0.35} metalness={0.12} />
          </mesh>
          <mesh position={[0, 0, 0.003]} castShadow>
            <circleGeometry args={[0.014, 5]} />
            <meshStandardMaterial color="#1b2430" roughness={0.2} />
          </mesh>
        </group>
      ))}
      <mesh position={[0, 0, 0.001]} castShadow>
        <boxGeometry args={[0.022, 0.004, 0.004]} />
        <meshStandardMaterial color="#1b2430" roughness={0.35} />
      </mesh>
    </group>
  );
}

function Bandana(): JSX.Element {
  return (
    <group position={[0, -0.002, 0.034]}>
      <mesh rotation={[Math.PI / 2, 0, 0]} castShadow>
        <torusGeometry args={[0.056, 0.011, 10, 28]} />
        <meshStandardMaterial color="#d43f3a" roughness={0.82} />
      </mesh>
      <mesh position={[0.035, -0.032, 0.024]} rotation={[0.12, 0, -0.28]} castShadow>
        <coneGeometry args={[0.018, 0.07, 3]} />
        <meshStandardMaterial color="#d43f3a" roughness={0.86} />
      </mesh>
    </group>
  );
}

function Jetpack(): JSX.Element {
  return (
    <group position={[0, -0.012, -0.036]}>
      {[-0.028, 0.028].map((x) => (
        <group key={x} position={[x, 0, 0]} rotation={[0.1, 0, 0]}>
          <mesh castShadow>
            <cylinderGeometry args={[0.018, 0.018, 0.095, 16]} />
            <meshStandardMaterial color="#57606f" roughness={0.38} metalness={0.55} />
          </mesh>
          <mesh position={[0, -0.058, 0]} castShadow>
            <coneGeometry args={[0.017, 0.032, 16]} />
            <meshStandardMaterial color="#f08b2e" emissive="#8a2f00" emissiveIntensity={0.18} roughness={0.42} />
          </mesh>
        </group>
      ))}
      <mesh position={[0, 0.012, 0.014]} castShadow>
        <boxGeometry args={[0.082, 0.055, 0.018]} />
        <meshStandardMaterial color="#303844" roughness={0.45} metalness={0.4} />
      </mesh>
    </group>
  );
}
```

Add the components to `PROCEDURAL_ACCESSORIES`:

```ts
  StarGlasses,
  Bandana,
  Jetpack,
```

- [ ] **Step 3: Register the backup pieces**

Add these items to `allWardrobeItems` in `src/wardrobe/registry.ts`:

```ts
  {
    id: 'star-glasses',
    label: 'Star Glasses',
    slot: 'face',
    kind: 'procedural',
    component: 'StarGlasses',
    source: CUSTOM_SOURCE,
    transform: { anchor: 'faceBridge', position: [0, 0, 0], rotation: [0, 0, 0], scale: 0.74 },
    tags: ['playful', 'costume'],
  },
  {
    id: 'bandana',
    label: 'Bandana',
    slot: 'neck',
    kind: 'procedural',
    component: 'Bandana',
    source: CUSTOM_SOURCE,
    transform: { anchor: 'chestFront', position: [0, 0, 0], rotation: [0, 0, 0], scale: 0.56 },
    tags: ['pirate', 'pet-fashion'],
  },
  {
    id: 'jetpack',
    label: 'Jetpack',
    slot: 'back',
    kind: 'procedural',
    component: 'Jetpack',
    source: CUSTOM_SOURCE,
    transform: { anchor: 'upperBack', position: [0, 0, 0], rotation: [0, 0, 0], scale: 0.78 },
    tags: ['space', 'costume'],
  },
```

- [ ] **Step 4: Keep the existing fitted cape/collar/scarf edits and run tests**

Review current diffs:

```bash
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'git diff -- src/accessories/body/Cape.tsx src/accessories/neck/Collar.tsx src/accessories/neck/Scarf.tsx'
```

Keep the current direction:

- `Cape.tsx`: partial-cylinder cape wrapping the back, with front clasp.
- `Collar.tsx`: torus rotated by `Math.PI / 2` for the vertical neck.
- `Scarf.tsx`: torus rotated by `Math.PI / 2` with shorter dangling ends.

Run:

```bash
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'npm test -- src/wardrobe/registry.test.ts'
```

Expected: PASS.

- [ ] **Step 5: Commit the procedural polish**

```bash
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'git add src/accessories/body/Cape.tsx src/accessories/neck/Collar.tsx src/accessories/neck/Scarf.tsx src/wardrobe/procedural.tsx src/wardrobe/registry.ts src/wardrobe/registry.test.ts && git commit -m "feat: polish fitted procedural accessories"'
```

---

### Task 4: Rendering, Scene, And Panel Polish

**Files:**
- Modify: `src/wardrobe/WardrobeItem.tsx`
- Modify: `src/environments/Studio.tsx`
- Modify: `src/App.tsx`
- Modify: `src/ui/WardrobePanel.tsx`
- Modify: `src/index.css`
- Modify: `src/ui/WardrobePanel.test.tsx`

- [ ] **Step 1: Add a panel test for richer item count and labels**

In `src/ui/WardrobePanel.test.tsx`, append:

```ts
  it('renders scan-friendly labels for the expanded costume box wardrobe', () => {
    const html = renderToStaticMarkup(<WardrobePanel />);

    expect(html).toContain('Khronos Shades');
    expect(html).toContain('Star Glasses');
    expect(html).toContain('Jetpack');
    expect(html).toContain('wardrobe items');
  });
```

Run:

```bash
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'npm test -- src/ui/WardrobePanel.test.tsx'
```

Expected: PASS after Tasks 2 and 3; FAIL if the new items were not registered.

- [ ] **Step 2: Add GLB load failure logging**

In `src/wardrobe/WardrobeItem.tsx`, add an error boundary-style fallback by importing `useEffect` and wrapping `GlbItem` in a component that logs missing assets. Replace the current GLB branch with:

```tsx
      ) : (
        <Suspense fallback={null}>
          <GlbItem item={item} />
        </Suspense>
      )}
```

Keep the Suspense behavior, and inside `GlbItem` add material normalization in the traverse block:

```ts
        mesh.castShadow = true;
        mesh.receiveShadow = true;
        const material = mesh.material;
        if (Array.isArray(material)) {
          material.forEach((mat) => {
            mat.needsUpdate = true;
          });
        } else {
          material.needsUpdate = true;
        }
```

If `useGLTF` throws during manual browser verification, add a separate follow-up task for an error boundary; do not add speculative state here.

- [ ] **Step 3: Improve default camera framing**

In `src/App.tsx`, change the Canvas camera and OrbitControls target to:

```tsx
          camera={{ position: [1.1, 0.62, 1.25], fov: 42, near: 0.05, far: 50 }}
```

and:

```tsx
            target={[0, 0.17, 0.08]}
```

- [ ] **Step 4: Warm the studio lighting without obscuring the ferret texture**

In `src/environments/Studio.tsx`, adjust these values:

```tsx
      <color attach="background" args={['#f7f8f6']} />

      <ambientLight intensity={0.48} color="#fffaf0" />
```

For the key light, use:

```tsx
        position={[2.6, 3.6, 2.2]}
        intensity={1.25}
```

For the fill and rim lights, use:

```tsx
      <directionalLight position={[-2.4, 2.2, 1.6]} intensity={0.42} color="#f4fbff" />
      <directionalLight position={[0, 3.2, -3.2]} intensity={0.58} color="#d8e8ff" />
```

For the floor material, use:

```tsx
        <meshStandardMaterial color="#ecefeb" roughness={0.88} />
```

- [ ] **Step 5: Polish wardrobe tile density**

In `src/index.css`, update `.wardrobe-panel` width to:

```css
  width: min(460px, calc(100vw - 24px));
```

Update `.wardrobe-item` to make item labels stable with a larger catalog:

```css
.wardrobe-item {
  min-height: 58px;
  border: 1px solid rgba(0, 0, 0, 0.12);
  background: rgba(255, 255, 255, 0.82);
  color: #202020;
  border-radius: 6px;
  padding: 8px;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;
  gap: 3px;
  text-align: left;
  font: inherit;
  overflow: hidden;
}

.wardrobe-item span,
.wardrobe-item small {
  max-width: 100%;
  overflow-wrap: anywhere;
}
```

- [ ] **Step 6: Run focused UI and registry tests**

```bash
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'npm test -- src/ui/WardrobePanel.test.tsx src/wardrobe/registry.test.ts'
```

Expected: PASS.

- [ ] **Step 7: Commit rendering and presentation polish**

```bash
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'git add src/wardrobe/WardrobeItem.tsx src/environments/Studio.tsx src/App.tsx src/ui/WardrobePanel.tsx src/index.css src/ui/WardrobePanel.test.tsx && git commit -m "feat: polish ferret presentation"'
```

---

### Task 5: Full Verification And Browser Fit Tuning

**Files:**
- Modify only files needed to fix verification failures found in this task.

- [ ] **Step 1: Run the full automated suite**

```bash
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'npm test'
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'npm run build'
```

Expected: tests pass. Build passes with only the existing Vite large chunk warning if it still appears.

- [ ] **Step 2: Start the dev server**

```bash
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'npm run dev -- --host 0.0.0.0'
```

Expected: Vite prints a local URL, normally `http://localhost:5173/`.

- [ ] **Step 3: Browser-check five loose mixed outfits**

Use the in-app browser at `http://localhost:5173/`. Check these combinations:

1. `Crown` + `Khronos Shades` + `Bandana` + `Tutu` + `Jetpack` + `Slippers`.
2. `Pirate Hat` + `Eyepatch` + `Spectrum Charm` + `Sweater` + `Cape` + `Boots`.
3. `Wizard Hat` + `Star Glasses` + `Scarf` + `Clearcoat Shield` + `Socks`.
4. `Cowboy Hat` + `Sunglasses` + `Collar` + `Toy Block` + `Backpack` + `Slippers`.
5. `Party Hat` + `Khronos Shades` + `Bowtie` + `Tutu` + `Wings` + `Boots`.

For each outfit, orbit to front, side, and three-quarter views. Confirm:

- Face items sit near the snout/eye bridge and do not hide the whole head.
- Neck items sit around the vertical neck/chest area and do not float forward.
- Back items attach to upper back and do not sink into the floor.
- Feet items appear on all four foot anchors.
- The natural ferret texture remains visually dominant.

- [ ] **Step 4: Tune transforms only for observed fit failures**

If a new GLB item is visibly off, adjust only its `transform` in `src/wardrobe/registry.ts`.

Use these bounded transform changes first:

```ts
// Face items: move closer/farther from snout by z increments of 0.004.
position: [0, 0.002, 0.008]

// Neck charms: move down/up by y increments of 0.006.
position: [0, -0.038, 0.018]

// Back shields/packs: move away from the body by z increments of -0.006.
position: [0, -0.004, -0.032]
```

After each transform change, reload the browser and re-check only the affected item.

- [ ] **Step 5: Verify save/load with one mixed outfit**

In the app:

1. Pick `Party Hat`, `Khronos Shades`, `Bandana`, `Tutu`, `Jetpack`, and `Boots`.
2. Enter look name `costume-box-smoke`.
3. Click `Save`.
4. Click `Reset Outfit`.
5. Enter `costume-box-smoke`.
6. Click `Load`.

Expected: the same mixed outfit returns.

- [ ] **Step 6: Re-run final commands after any tuning**

```bash
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'npm test'
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'npm run build'
```

Expected: both pass.

- [ ] **Step 7: Commit verification fixes**

If Step 4 changed files, commit them:

```bash
wsl -d Ubuntu --cd /home/gilhooleyp/projects/ferret -e sh -lc 'git add src/wardrobe/registry.ts src/accessories/body/Cape.tsx src/accessories/neck/Collar.tsx src/accessories/neck/Scarf.tsx src/accessories/feet/Boots.tsx src/accessories/feet/Socks.tsx && git commit -m "fix: tune costume box accessory fit"'
```

If Step 4 made no file changes, do not create an empty commit.
