# Requirements

## Purpose

This document defines the requirements for Jump Quest, a stylized 2D
side-scrolling platformer built in Unity. It records the approved technical
architecture and the (still-to-be-authored) gameplay requirements.

---

## Architecture Decision (approved 2026-11-25)

Jump Quest is a **pure 2D Unity project**.

- The original 3D "Get Started" Starter template was **removed**.
- A fresh Unity **Universal 2D** project now lives at `game/jump-quest`.
- Only the 2D project exists under `game/`.
- Decisions, options and trade-offs are recorded in the project history;
  independent QA verified the migration (new project opens in Unity, uses 2D
  components, has no dependency on the old 3D template).

---

## Technical Requirements

### Engine & Project

- **Unity 6000.6.7f1** (Unity 6.6).
- Project located at `game/jump-quest`.
- Pure 2D project — no dependency on any 3D Starter/tutorial template.
- Source assets are not committed with build artifacts; `Library/`, `Logs/`,
  and `Temp/` are generated, not sources.

### Rendering (2D URP)

- **Universal Render Pipeline (URP) 17.6.0** configured with the **2D Renderer**
  (`Assets/Settings/Renderer2D.asset`).
- Side-view, **orthographic** camera (per `docs/VISUAL_STYLE_GUIDE.md`).
- 2D lighting via `Light2D` (the default scene includes a Global Light 2D).

### Physics, Input & Tooling

- **2D physics** (`ProjectSettings/Physics2DSettings.asset`); gameplay uses
  `Rigidbody2D` / `Collider2D`.
- **New Input System** (`activeInputHandler: 1`), `com.unity.inputsystem 1.20.1`.
- 2D tooling available: `com.unity.2d.sprite`, `com.unity.2d.animation`,
  `com.unity.2d.aseprite`, `com.unity.2d.psdimporter`, `com.unity.2d.spriteshape`,
  `com.unity.2d.tilemap`, `com.unity.2d.tilemap.extras`, `com.unity.2d.tooling`.
- UI via `com.unity.ugui 2.6.0`; timeline `6.6.0`; visual scripting `1.9.12`;
  test framework `1.8.0`.

### Scenes & Assets

- Default scene: `Assets/Scenes/SampleScene.unity` (referenced in Build Settings).
- Renderer/pipeline settings live in `Assets/Settings/`.
- Art follows `docs/VISUAL_STYLE_GUIDE.md` and approved references in
  `assets/references/`.

---

## Constraints

- Do not modify the Unity project or art assets without an assigned task.
- Do not introduce 3D gameplay, 3D physics, or 3D template dependencies.
- Do not change approved visual guidelines or master reference assets without
  approval.
- Keep changes minimal and reversible.

---

## Open Items / Follow-ups

- [ ] Set the Unity **product name** to `jump-quest` (currently `2D_URP`) and
      choose a company name (currently `DefaultCompany`).
- [ ] Author gameplay requirements and acceptance criteria (the section below).
- [ ] Define target platforms and build settings.
- [ ] Approve the visual direction (see `docs/VISUAL_STYLE_GUIDE.md` §14).

---

## Game Requirements

_Not yet authored._ Functional gameplay requirements and acceptance criteria are
to be defined here (a separate, human-approved task). Until this section exists,
QA can only verify technical/build-level criteria.
