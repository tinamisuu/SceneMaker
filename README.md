# SceneMaker

Turn a reference photo or illustration into an editable Blender scene with Codex. SceneMaker guides the reconstruction from camera matching and scale estimates through geometry, materials, lighting, and a side-by-side render comparison.

## Install

In Codex, enter:

```text
Use $skill-installer to install https://github.com/tinamisuu/SceneMaker/tree/main/skills/scenemaker
```

Use a Codex session with access to Blender and a writable project folder. No separate SceneMaker API key is required.

## Try it

Attach a reference photo and enter:

```text
Use $scenemaker to recreate the attached photograph in Blender. Save an editable .blend
with packed textures, show the first render beside the reference, and tell me which
dimensions you estimated.
```

A second viewpoint or a known measurement helps resolve depth and scale. For a single photograph, the skill asks Codex to label inferred dimensions and geometry hidden from the camera.
