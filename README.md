# TurboWarp-Visual-Tracking

<img src="assets/block-icon.svg" alt="" width="48" height="48">

English | [日本語](README.ja.md)

Initial TurboWarp extension scaffold for visual-tracking. This repository is based on `turbowarp-extension-template` v0.4.0. The proposed runtime algorithms are not implemented yet.

## What it does

Currently provides only the template's `hello [NAME]` smoke-test block, a Vite bundle, an API manifest, tests and CI. It does not perform synchronization, tracking, or reconstruction.

## Planned implementation

[The marker tracking provider design](docs/marker-tracking-provider.md) covers the first provider: 6-DoF pose for planar fiducial markers of known size, which is the part of the proposal below that can be built and verified now. It is not SLAM, and it publishes through a boundary the larger system can keep.

Responsibilities, dependencies, acceptance criteria and rollback are described below, and the same proposal is in [README.ja.md](README.ja.md).

### Purpose

Develop a TurboWarp extension that provides a common foundation for camera pose tracking.

### Planned work

- Connect a feature-extraction provider, and match and track feature points across frames and across cameras.
- Estimate the pose of a camera or a rig with PnP / RANSAC / triangulation / local optimization.
- Manage the sparse map, tracking quality, tracking loss and relocalization, and provide them to AR and reconstruction.

### Relationships between packages

- camera-source: intrinsic calibration and images.
- time-space-sync: correspondence of capture times and the placement of a fixed rig.
- Feature-extraction provider: an implementation that provides extraction and tracking together is also acceptable.
- AR / photogrammetry: the consumers of the pose and the sparse map.

### Design constraints

Keep the placement inside a fixed rig separate from the pose of a moving rig. A monocular camera needs conditions for initialization and real-world scale. Image processing is a WebGPU candidate; geometric estimation and map management are Worker and WASM candidates; GPU readback is kept to a minimum.

### Staged rollout and acceptance criteria

1. Confirm where the existing implementation lives, its API and the calibration format, and settle the scope in the related GitHub Issue.
2. Implement a minimal path that stays compatible. The feature flag for the new path defaults to OFF, and the place where it is set is defined when it is introduced.
3. Measure trajectory error, latency and tracking-loss rate with calibrated stereo input, and never output an invalid pose as a normal value when tracking is lost.
4. Record integration verification with a real camera in addition to unit verification.

### Rollback

Keep the old path that the code was extracted from during the migration, and switch back by turning the flag OFF. Keep compatible reading of the saved calibration format. The initial scaffold has neither an algorithm nor a flag yet.

### Task management

This document is a local draft proposal. Before implementation starts, record dependencies, the definition of done, a checklist and start/done/blocked logs in this repository's GitHub Issues. Creating or posting Issues is not part of this initial placement.

## Planned architecture

```mermaid
flowchart TD
    Camera["camera-source: images, intrinsic calibration"] --> Sync["time-space-sync: time, placement"]
    Camera --> Tracking["visual-tracking: pose, sparse map"]
    Sync --> Tracking
    Tracking --> AR["AR: session, anchors"]
    Tracking --> Reconstruction["photogrammetry: depth, shape"]
    Camera --> Reconstruction
    Sync --> Reconstruction
    Camera --> Motion["realtime-motion-capture: body pose"]
    Sync --> Motion
    AR --> Rendering["aframe: rendering"]
    Reconstruction --> Rendering
    Motion --> Rendering
```

Arrows indicate provider → consumer. This is a proposal; these integrations are not implemented in the scaffold.

## Requirements and safety

Node.js >=24 and pnpm 11.28.8. The current sample runs sandboxed. Future camera/WebGPU integration requires an explicitly implemented unsandboxed runtime and capability checks. Published packages and hosted documentation are not available as part of this scaffold.

## Development

```bash
npm install --global corepack@latest
corepack enable
pnpm install --frozen-lockfile
pnpm run build
pnpm run typecheck
pnpm run lint
pnpm run test
pnpm run repo:check
```

Package identity: `@kubohiroya/turbowarp-visual-tracking@0.6.0` (initial scaffold; tracking algorithms are not implemented).
Bundle: `dist/visual-tracking.js`. Contract: `dist/extension-manifest.json`.

`pnpm run check` additionally checks generated files against Git. Run it after the initial files have been committed. No initial commit or remote publication is performed by scaffolding.

## Block reference

<!-- BEGIN GENERATED BLOCKS -->

### `hello [NAME]`

Returns a localized greeting for the supplied name.

| Property | Value |
|---|---|
| Type | Reporter |
| Opcode | `hello` |
| `NAME` | String, default: `world` |

<!-- END GENERATED BLOCKS -->

## License

MPL-2.0. See [LICENSE](LICENSE).
