# Jump Quest — Visual Style Guide

**Document status:** Draft  
**Version:** 0.1  
**Purpose:** Define and maintain visual consistency across all game assets.

---

# 1. Visual Identity

## 1.1 Overall Art Direction

Jump Quest uses a stylized 2D cartoon art direction.

The visual identity should feel:

- Colorful and welcoming.
- Playful and adventurous.
- Visually clear and easy to understand.
- Polished but not excessively detailed.
- Consistent across every game element.

The game should look like a professionally illustrated 2D platformer rather than a collection of unrelated AI-generated images.

## 1.2 Camera and Perspective

- 2D side-view perspective.
- Orthographic camera.
- Objects should be designed for a side-scrolling platformer.
- Avoid isometric and top-down perspectives.
- Keep gameplay objects visually distinguishable from decorative elements.

## 1.3 Art Style Rules

- Stylized cartoon shapes.
- Consistent proportions.
- Smooth, clean silhouettes.
- Controlled shading and highlights.
- Consistent outline treatment.
- Avoid photorealism.
- Avoid mixing pixel art, vector art, and realistic artwork.

---

# 2. Color System

The Designer must use a controlled color palette.

## 2.1 Palette Rules

Define approved colors for:

- Primary environment colors.
- Secondary environment colors.
- Character colors.
- Enemy colors.
- Collectible colors.
- UI colors.
- Hazard and warning colors.

Do not introduce major new colors without approval.

## 2.2 Color Usage

- Gameplay objects must stand out from backgrounds.
- Hazards must be immediately recognizable.
- Collectibles must attract attention.
- UI colors must remain readable.
- Avoid excessive saturation across the entire scene.

**Note:** Exact HEX color values will be added after the first environment and character concept are approved.

---

# 3. Lighting and Shading

All assets must follow the same rendering principles.

- Use one consistent primary light direction.
- Maintain consistent highlight placement.
- Use compatible shadow softness.
- Avoid realistic lighting effects that conflict with the cartoon style.
- Keep characters and interactive objects visually readable.

The approved reference assets determine the final lighting treatment.

---

# 4. Surface Materials and Textures

Materials must be stylized to match the overall art direction.

| Material | Visual treatment |
|---|---|
| Grass | Soft stylized organic shapes |
| Dirt | Subtle irregular details |
| Stone | Simplified rock shapes |
| Wood | Stylized grain patterns |
| Metal | Clean highlights and limited reflections |
| Ice | Smooth surfaces with subtle highlights |
| Water | Simplified waves and reflections |

Rules:

- Use compatible texture detail across assets.
- Avoid highly realistic surface textures.
- Avoid excessive noise and tiny details.
- Materials should remain recognizable at normal gameplay camera distance.
- Use seamless textures only when the asset requires tiling.

---

# 5. Character Design

All characters must follow a shared design language.

## 5.1 Main Character

- Distinctive silhouette.
- Readable body proportions.
- Expressive face.
- Consistent color treatment.
- Clearly visible limbs during movement.
- Suitable for animation.

## 5.2 Animation Requirements

Plan for these animations:

- Idle.
- Run.
- Jump.
- Fall.
- Land.
- Death.

Animation frames must preserve:

- Character proportions.
- Character identity.
- Clothing and accessories.
- Color palette.
- Outline thickness.

Never redesign the character between animation frames.

---

# 6. Environment and Level Assets

All environment assets must follow the same art direction.

Required asset categories:

- Ground platforms.
- Floating platforms.
- Grass surfaces.
- Dirt and stone terrain.
- Background scenery.
- Trees and vegetation.
- Rocks and environmental decorations.
- Bridges and structures.
- Environmental hazards.

## Platform Rules

- Gameplay platforms must have readable edges.
- Their collision boundaries must be visually understandable.
- Decorative details must not obscure platform boundaries.
- Platform variations must look like part of the same material family.

## Background Rules

- Background elements should not compete with gameplay objects.
- Use visual depth to distinguish foreground, gameplay layer, and background.
- Maintain consistent perspective and lighting.

---

# 7. Enemies and Obstacles

Enemies must be visually distinct from the environment.

- Clear silhouettes.
- Consistent proportions.
- Recognizable threat behavior.
- Consistent outlines and shading.
- Distinct appearance from collectible objects.

Hazards must communicate danger immediately.

---

# 8. User Interface

UI elements must belong to the same visual universe.

- Consistent typography.
- Consistent corner treatments.
- Consistent button shapes.
- Consistent icon style.
- Consistent color usage.
- Readable text at normal gameplay resolution.

UI should be visually compatible with the game without distracting from gameplay.

---

# 9. Technical Asset Standards

The Designer must coordinate with the Developer before producing final assets.

## General Requirements

- Prefer PNG for transparent sprites.
- Use transparent backgrounds for isolated characters and objects.
- Keep sprite dimensions consistent with their intended Unity usage.
- Use clear and descriptive filenames.
- Avoid unnecessary empty space around sprites.
- Keep sprite origins and animation alignment consistent.

## Naming Convention

Use lowercase snake_case.

Examples:

- player_idle.png
- player_run.png
- enemy_slime.png
- platform_grass.png
- collectible_coin.png
- background_forest.png

## Sprite Sheets

When generating sprite sheets:

- Use consistent frame dimensions.
- Maintain consistent character scale.
- Keep animation frames aligned.
- Avoid mixing unrelated assets in one sheet.
- Provide frame count and animation order.

Exact resolutions and Unity import settings will be established with the Developer.

---

# 10. Reference Asset System

The following directory contains approved visual references:

assets/references/

Suggested structure:

- characters/
- environments/
- platforms/
- enemies/
- ui/
- color_palettes/

Reference assets have priority over newly generated concepts.

The Designer must inspect relevant references before generating new assets.

Never assume an unapproved generated image is an official reference.

---

# 11. Asset Production Workflow

For every new asset:

1. Read this document.
2. Identify the asset category.
3. Review relevant approved reference assets.
4. Define the required dimensions and format.
5. Generate the asset.
6. Compare it against the established visual identity.
7. Check consistency with existing production assets.
8. Submit it for approval.
9. Only add it to the approved asset collection after acceptance.

---

# 12. Quality Checklist

Before submitting any asset, verify:

- [ ] Matches the approved art direction.
- [ ] Uses compatible colors.
- [ ] Matches outline and shading conventions.
- [ ] Uses compatible texture detail.
- [ ] Has correct perspective.
- [ ] Has appropriate dimensions.
- [ ] Has correct transparency where needed.
- [ ] Has a descriptive filename.
- [ ] Is consistent with approved references.
- [ ] Is suitable for its intended use in Unity.

---

# 13. Change Management

Only the Project Director (human) can approve major changes to the visual identity.

The Designer may propose improvements but must not independently change:

- Overall art style.
- Main color palette.
- Character design.
- Lighting direction.
- Perspective.
- Rendering style.

All approved changes must be reflected in this document.

---

# 14. Current Approval Status

The visual direction in this document is a proposal.

Before final production, approve:

- [ ] Overall art style.
- [ ] Color palette.
- [ ] Lighting and shading.
- [ ] Main character concept.
- [ ] Environment concept.
- [ ] Platform and material concepts.

**Production rule:** Do not produce large batches of final assets until the visual direction and master reference assets have been approved.