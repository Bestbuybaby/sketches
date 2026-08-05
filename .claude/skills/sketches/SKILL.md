---
name: sketches-conventions
description: Development conventions and patterns for sketches. TypeScript Express project with conventional commits.
---

# Sketches Conventions

> Generated from [Bestbuybaby/sketches](https://github.com/Bestbuybaby/sketches) on 2026-08-05

## Overview

This skill teaches Claude the development patterns and conventions used in sketches.

## Tech Stack

- **Primary Language**: TypeScript
- **Framework**: Express
- **Architecture**: hybrid module organization
- **Test Location**: separate

## When to Use This Skill

Activate this skill when:
- Making changes to this repository
- Adding new features following established patterns
- Writing tests that match project conventions
- Creating commits with proper message format

## Commit Conventions

Follow these commit message conventions based on 1 analyzed commits.

### Commit Style: Conventional Commits

### Prefixes Used

- `chore`

### Message Guidelines

- Average message length: ~78 characters
- Keep first line concise and descriptive
- Use imperative mood ("Add feature" not "Added feature")


*Commit message example*

```text
chore(deps): bump the npm_and_yarn group across 11 directories with 18 updates
```

## Architecture

### Project Structure: Single Package

This project uses **hybrid** module organization.

### Configuration Files

- `container/package.json`
- `package.json`
- `sketches/box-edge-outline/package.json`
- `sketches/character-animation/basic/package.json`
- `sketches/character-animation/mixamo-animations/package.json`
- `sketches/d3/force-directed-graph/package.json`
- `sketches/falling-sand/package.json`
- `sketches/fractals/mandelbrot-set/package.json`
- `sketches/game-of-life/package.json`
- `sketches/game-ui-ux/unlock-pointer-lock/package.json`
- `sketches/glsl-shaders-from-scratch/common-functions-and-tricks/fract-and-friends/package.json`
- `sketches/glsl-shaders-from-scratch/common-functions-and-tricks/min-max-clamp-saturate/package.json`
- `sketches/glsl-shaders-from-scratch/common-functions-and-tricks/step-mix-smoothstep/package.json`
- `sketches/glsl-shaders-from-scratch/intro/attributes/package.json`
- `sketches/glsl-shaders-from-scratch/intro/uniforms/package.json`
- `sketches/glsl-shaders-from-scratch/intro/varyings/package.json`
- `sketches/glsl-shaders-from-scratch/lighting-models/package.json`
- `sketches/glsl-shaders-from-scratch/raymarching/basic/package.json`
- `sketches/glsl-shaders-from-scratch/raymarching/terrain/package.json`
- `sketches/glsl-shaders-from-scratch/textures/addressing/package.json`
- `sketches/glsl-shaders-from-scratch/textures/alpha/package.json`
- `sketches/glsl-shaders-from-scratch/textures/basic/package.json`
- `sketches/glsl-shaders-from-scratch/toon-shading/package.json`
- `sketches/glsl-shaders-from-scratch/vector-operations-and-math/shaping-functions/package.json`
- `sketches/glsl-shaders-from-scratch/vector-operations-and-math/sin-cos/package.json`
- `sketches/glsl-shaders-from-scratch/vertex-shaders/pop-in/package.json`
- `sketches/glsl-shaders-from-scratch/vertex-shaders/warped-sphere/package.json`
- `sketches/grid-pathfinding/package.json`
- `sketches/intro/package.json`
- `sketches/lines/image/package.json`
- `sketches/melodic-marble-run/package.json`
- `sketches/nature/grass-2/package.json`
- `sketches/nature/grass/package.json`
- `sketches/p2-es/kinematic-character-controller/package.json`
- `sketches/p2-es/marching-cubes-goo/package.json`
- `sketches/p2-es/pixelated-text/package.json`
- `sketches/p2-es/top-down-character-controller/package.json`
- `sketches/particles/instanced-particles/package.json`
- `sketches/postprocessing/emissive-bloom/package.json`
- `sketches/postprocessing/pixelation/package.json`
- `sketches/procedural-generation/diamond-square-heightmap/package.json`
- `sketches/procedural-generation/l-systems/package.json`
- `sketches/procedural-generation/pixelated-planet/package.json`
- `sketches/rapier/arcade-vehicle-controller/package.json`
- `sketches/rapier/ball-pit-mixer/package.json`
- `sketches/rapier/cluster/package.json`
- `sketches/rapier/custom-raycast-vehicle/package.json`
- `sketches/rapier/custom-spring/package.json`
- `sketches/rapier/dynamic-raycast-vehicle-controller/package.json`
- `sketches/rapier/kinematic-character-controller/package.json`
- `sketches/rapier/pointer-controls/package.json`
- `sketches/rapier/pointer-raycasting/package.json`
- `sketches/rapier/raycasting/package.json`
- `sketches/rapier/revolute-joint-vehicle/package.json`
- `sketches/raytracing/hello-world/package.json`
- `sketches/recast-navigation/busy-street-crossing/package.json`
- `sketches/recast-navigation/character-controller/package.json`
- `sketches/recast-navigation/dynamic-tiled-navmesh/package.json`
- `sketches/recast-navigation/rigid-body-agent/package.json`
- `sketches/sticky-notes/package.json`
- `sketches/threejs-journey/03-basic/package.json`
- `sketches/threejs-journey/05-transforms/package.json`
- `sketches/threejs-journey/06-animations/package.json`
- `sketches/threejs-journey/07-cameras/package.json`
- `sketches/threejs-journey/09-geometries/package.json`
- `sketches/threejs-journey/11-textures/package.json`
- `sketches/threejs-journey/12-materials/package.json`
- `sketches/threejs-journey/13-text/package.json`
- `sketches/threejs-journey/15-lights/package.json`
- `sketches/threejs-journey/16-shadows/package.json`
- `sketches/threejs-journey/17-haunted-house/package.json`
- `sketches/threejs-journey/18-1-particles/package.json`
- `sketches/threejs-journey/18-2-particles/package.json`
- `sketches/threejs-journey/19-galaxy-generator/package.json`
- `sketches/threejs-journey/27-shaders/package.json`
- `sketches/threejs-journey/28-raging-sea/package.json`
- `sketches/threejs-journey/29-animated-galaxy/package.json`
- `sketches/threejs-journey/30-modified-materials/package.json`
- `sketches/transparency/face-sorting/package.json`
- `sketches/tris-in-box/package.json`
- `sketches/tsl/gradient/package.json`
- `sketches/tsl/hello-world/package.json`
- `sketches/tsl/raging-sea/package.json`
- `sketches/voxels/simple-voxels/box-character-controller/package.json`
- `sketches/voxels/simple-voxels/building/package.json`
- `sketches/voxels/simple-voxels/fly-controls/package.json`
- `sketches/voxels/simple-voxels/graph-search-pathfinding/package.json`
- `sketches/voxels/simple-voxels/metropolis/package.json`
- `sketches/voxels/simple-voxels/multiple-worlds/package.json`
- `sketches/voxels/simple-voxels/rapier-physics/package.json`
- `sketches/voxels/simple-voxels/sphere/package.json`
- `sketches/voxels/simple-voxels/voxelize/package.json`
- `sketches/voxels/textured-voxels/sphere/package.json`
- `sketches/voxels/textured-voxels/texture-atlas/package.json`
- `sketches/xr/basic-vr/package.json`
- `sketches/z-fighting-mitigations/package.json`

### Guidelines

- This project uses a hybrid organization
- Follow existing patterns when adding new code

## Code Style

### Language: TypeScript

### Naming Conventions

| Element | Convention |
|---------|------------|
| Files | camelCase |
| Functions | camelCase |
| Classes | PascalCase |
| Constants | SCREAMING_SNAKE_CASE |

### Import Style: Relative Imports

### Export Style: Named Exports


*Preferred import style*

```typescript
// Use relative imports
import { Button } from '../components/Button'
import { useAuth } from './hooks/useAuth'
```

*Preferred export style*

```typescript
// Use named exports
export function calculateTotal() { ... }
export const TAX_RATE = 0.1
export interface Order { ... }
```

## Best Practices

Based on analysis of the codebase, follow these practices:

### Do

- Use conventional commit format (feat:, fix:, etc.)
- Use camelCase for file names
- Prefer named exports

### Don't

- Don't write vague commit messages
- Don't deviate from established patterns without discussion

---

*This skill was auto-generated by [ECC Tools](https://ecc.tools). Review and customize as needed for your team.*
