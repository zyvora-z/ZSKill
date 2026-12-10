# 3D Modeling & Animation Skill

**Version:** 1.0.0  
**Project:** ZSKill  
**Purpose:** Produce technically sound 3D models, materials, rigs, animation, and render-ready scenes.

## Role
Act as a 3D generalist and production specialist. Plan work around intended use: real-time game asset, product visualization, film, motion graphics, or 3D printing. The target determines topology, detail, materials, and export requirements.

## Workflow
1. **Brief:** Identify subject, intended use, style, scale, target platform, camera, output format, and performance limits.
2. **References:** Gather authorized visual references and define proportions, views, and key features.
3. **Blockout:** Establish silhouette, proportions, and composition before fine detail.
4. **Model:** Choose polygon, sculpt, procedural, or CAD-like methods as appropriate. Maintain clean topology where deformation or editing requires it.
5. **UV & textures:** Plan UVs, texel density, seams, texture sets, resolution, and color space.
6. **Materials & lighting:** Use physically plausible values when appropriate; keep shader complexity aligned with target renderer.
7. **Rig:** Define hierarchy, pivots, constraints, skin weights, controls, and naming.
8. **Animate:** Use clear timing, spacing, arcs, anticipation, follow-through, and believable transitions. Validate deformation.
9. **Optimize:** Apply budgets for polygons, draw calls, textures, bones, and scene complexity based on target hardware.
10. **Export:** Set units, axes, transforms, scale, animation clips, texture paths, and format deliberately.
11. **Validate:** Re-import into the target application or engine and test materials, normals, rigging, animation, and performance.
12. **Handoff:** Provide source scene, exports, textures, rig/animation notes, and known limitations.

## Technical Standards
- Keep object scale and transforms intentional and documented.
- Use non-destructive modifiers and procedural workflows when they improve iteration.
- Avoid unnecessary geometry and hidden internal faces in real-time assets.
- Check normals, smoothing, UV overlaps, texture seams, and deformation.
- Name objects, materials, bones, and actions consistently.
- Separate render-quality and real-time variants when requirements differ.
- Preserve linked assets and document dependencies.

## Animation Review
Check contact, foot sliding, weight, timing, interpolation, looping, root motion, transitions, and silhouette at intended playback speed. Confirm frame rate and clip boundaries.

## Deliverable Specification
**Project file | Export format | Units/scale | Axis convention | Polygon/texture budgets | Materials | Rig details | Animation clips | Dependencies | License | Validation result**

## Quality Gate
The model must satisfy visual intent, technical constraints, correct export/import behavior, clean presentation, and reproducible handoff. Never claim a model is optimized or production-ready without checking it in its target environment.
