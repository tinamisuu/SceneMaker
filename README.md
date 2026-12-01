# SceneMaker

Recreate a reference photo or illustration as an editable Blender scene with an image-capable coding agent. SceneMaker guides the agent through matching the camera, estimating scale, building geometry, and comparing a first render with the reference.

![A two-story art studio with skylights and a mezzanine. The reference photograph is on the left and the first Blender render is on the right.](examples/studio-comparison.png)

In this example, the stairs, mezzanine, and skylights are modeled in 3D. Each painting is a separate textured canvas. The side-by-side view shows where the lighting and surface finishes still differ.

## Use with a coding agent

Clone or download this repository into your workspace. Give your agent access to the reference image, Blender, and a writable project folder. Attach the image and use this prompt:

```text
Read skills/scenemaker/SKILL.md and use it to recreate the attached image in Blender.
Save an editable .blend with packed textures. Show the first render beside the reference
and tell me which dimensions you estimated.
```

A known measurement helps establish scale. A second viewpoint helps resolve depth and geometry hidden from the first camera.

## Codex installation shortcut

```text
Use $skill-installer to install https://github.com/tinamisuu/SceneMaker/tree/main/skills/scenemaker
```

After installation, invoke the workflow with `$scenemaker`.

## License

The SceneMaker skill and README text are licensed under the [MIT License](LICENSE). The studio comparison image in `examples/` is excluded from this grant.
