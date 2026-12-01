---
name: scenemaker
description: Reconstruct a photographed or illustrated scene in editable Blender 3D. Use when a user provides one or more specific reference images and wants a Blender scene that reproduces their spatial composition, geometry, materials, and light. Verify the reference view and any requested camera movement in the delivered medium.
---

# SceneMaker

## Read the reference and establish scale

- Identify the primary image and the area to build. Use additional photos, plans, or measurements according to the brief. For a single-image experiment, record any dimensional anchors as measured or assumed. Mark hidden surfaces and unclear depths as inferred or unresolved. Model the inferred parts needed for the requested viewpoints.
- List the few relationships that must read correctly in the first view: dominant silhouettes, shared edges, overlaps, openings, and relative sizes. For fitted joinery or another tightly connected assembly, draw a simple elevation before building. Add a small depth section when it will resolve a consequential ambiguity. Honor any requested drawing review before editing geometry.
- Estimate the camera height, field of view, direction, and crop from perspective and landmarks. Save the camera and output aspect ratio. Use a neutral blockout to check the major volumes and their overlap before spending time on detailed assets or materials.

## Build and render in Blender

- Check that the chosen Blender entry point can render a tiny image if it has no recent successful run. Then make a small first render early. Follow the project's working launch method. Where the desktop app is the proven path, use its Python Console and run the local script with `runpy.run_path`. Pass script arguments with a small local wrapper if needed and restore the original arguments after the run. Use an isolated document or scene for a trial involving a script that resets or replaces scene data.
- Build editable objects and assemblies. For procedural work, put the inferred dimensions at the source of the geometry so a proportion change can regenerate the affected parts together. Use real openings, thickness, recesses, and edge profiles where they affect the reference view or parallax. Reuse suitable available models and source assets when they materially improve fidelity. Record the source and license of assets acquired for the scene.
- Give prominent finishes the correct mapping orientation and believable physical scale. Evaluate their base color, roughness, and reflections in the intended light. Place light at plausible openings and fixtures, then compare the direction and footprint of highlights and shadows. Test uncertain material or lighting adjustments with the camera and the other variables fixed.

## Verify and hand off

- Render a small preview and inspect it alongside the reference. Diagnose the largest visible differences through silhouettes and overlaps, surface patterns and reflectance, and the location and softness of light. Hold the comparison camera steady during revisions and keep the initial frame if useful for review. If startup, rendering, or export blocks the first result, tell the user before spending significant time on alternate runtimes.
- Save the editable `.blend`, the preview, and any script needed to regenerate the scene. Pack textures or supply working relative paths. Confirm the file contains the intended scene and camera and that its textures resolve. Link the saved files and state the main remaining mismatch or unverified assumptions.
- If a browser experience or movable camera was requested, check the real delivered scene from the opening camera and nearby reachable positions. Look for correct parallax, uncovered surfaces, credible occlusion, and material or lighting changes during movement. Verify the actual browser build for a browser deliverable. Keep camera movement within the modeled extent when the reconstruction covers only part of a space, and tell the user what movement you verified.
