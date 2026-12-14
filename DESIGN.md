# Startup City Builder – Game Design Document

**Project:** Startup City Builder  
**Version:** 1.0  
**Status:** Active – In Development  
**Technology:** Python 3.12 + Pygame 2.6.1

---

## 1. Design Vision

Startup City Builder should look like a modern, polished startup campus that players can gradually expand into a complete technology city.

The visual direction is inspired by modern city-building and management simulation games.

The game should feature:

- 2.5D and isometric-inspired visuals.
- Detailed architectural structures.
- Realistic shadows and depth.
- Beautiful greenery and landscaping.
- Well-designed roads and pathways.
- A clean and professional interface.
- Smooth visual interactions.

**Core principle:** Every element should contribute to the feeling of building a real, growing startup city.

## 2. Camera and Perspective

- Use a 2.5D visual style.
- Maintain a consistent perspective across buildings and environment elements.
- Use shadows and depth to create a three-dimensional appearance.
- Keep buildings visually distinguishable from the ground.
- Maintain consistent proportions between objects.

The existing grid-based placement system should remain functional while the visual appearance continues to improve.

## 3. Environment Design

### 3.1 Ground and Terrain

The city environment should include:

- Natural-looking grass.
- Procedural grass details.
- Subtle ground textures.
- Soft grid boundaries.
- A clearly defined city perimeter.

The ground should feel like an actual environment, not a flat coloured background.

### 3.2 Roads

Roads should feature:

- Clearly defined road surfaces.
- Consistent road widths.
- Automatic connections between neighbouring road tiles.
- Proper road edges and depth.
- Future vehicle movement.

### 3.3 Pathways

Pathways should include:

- Visible paving patterns.
- Subtle shadows and bevels.
- Consistent connections.
- Natural integration with buildings and landscaping.

### 3.4 Landscaping

Environmental elements should include:

- Trees with different visual variations.
- Streetlights.
- Benches.
- Flower beds.
- Additional decorative objects in future updates.

Landscaping should make the city feel alive without overcrowding the environment.

## 4. Building Design

Buildings are the most important visual elements of the game.

Each major building should have its own architectural identity.

### 4.1 Startup Office

A modern startup office representing the beginning of the player's business ecosystem.

### 4.2 Marketing Hub

A professional workspace representing marketing and business growth.

### 4.3 R&D Lab

A research facility representing innovation and technological development.

### 4.4 Tech Campus

A larger technology campus with a multi-tile footprint and detailed architectural elements.

### 4.5 Cloud Data Center

A large technology facility featuring server infrastructure, cooling systems, rooftop equipment and illuminated details.

### Building Design Standards

Every major building should aim to include:

- Distinctive architecture.
- Windows and structural details.
- Entrance and rooftop elements.
- Appropriate shadows.
- Depth and perspective.
- Recognizable colours and visual identity.

Avoid using plain coloured rectangles as final building artwork.

## 5. Lighting and Shadows

Lighting and shadows are essential for creating depth.

Design requirements:

- Soft projected building shadows.
- Contact shadows beneath objects.
- Roof and wall shading.
- Subtle highlights.
- Consistent light direction.
- Appropriate lighting effects for streetlights and illuminated structures.

Shadows should improve realism without making the environment too dark.

## 6. Colour Direction

The visual identity should use a modern technology-campus colour palette.

Suggested colour families:

| Element              | Colour Direction                 |
| -------------------- | -------------------------------- |
| Grass                | Natural green shades             |
| Roads                | Dark grey and charcoal           |
| Pathways             | Light grey and stone             |
| Startup buildings    | Modern neutral tones             |
| Technology buildings | Blue, grey and cyan accents      |
| Landscaping          | Natural green and floral colours |
| UI background        | Dark charcoal                    |
| Primary text         | White                            |
| Secondary text       | Soft grey                        |

Colours should remain consistent throughout the game.

## 7. User Interface Design

The interface should be clean, readable and easy to understand.

### HUD

The HUD should display:

- Money.
- Employees.
- Users.
- Innovation.
- Reputation.
- Total city income.

### Building Selection

The building selection interface should clearly communicate:

- Building name.
- Construction cost.
- Building category.
- Relevant statistics.
- Selection state.

### Future UI Improvements

- Main menu.
- Building information panels.
- Upgrade interface.
- Research interface.
- Achievement notifications.
- Settings menu.
- Save/load interface.

## 8. Animation and Visual Effects

Future visual improvements should include:

- Moving vehicles.
- Walking employees and citizens.
- Animated building details.
- Streetlight illumination.
- Construction animations.
- Small environmental animations.
- Smooth UI transitions.

Animations should be lightweight and should not negatively affect game performance.

## 9. Visual Consistency Rules

1. Maintain consistent building proportions.
2. Use a consistent lighting direction.
3. Avoid mismatched art styles.
4. Maintain consistent road and pathway dimensions.
5. Use shadows to create depth.
6. Keep the HUD readable.
7. Avoid unnecessary visual clutter.
8. Preserve existing artwork when refactoring code.
9. New buildings should match the established visual style.
10. Prioritize quality over adding large numbers of decorative objects.

## 10. Performance Considerations

- Reuse surfaces where possible.
- Avoid unnecessary object recreation every frame.
- Use efficient rendering techniques.
- Keep animations lightweight.
- Maintain smooth gameplay.
- Avoid visual effects that cause significant frame drops.

## 11. Future Visual Goals

The long-term visual goal is to transform the current city into a lively startup ecosystem with:

- Detailed technology campuses.
- More diverse architecture.
- Moving vehicles and people.
- Rich landscaping.
- Animated infrastructure.
- Improved UI and menus.
- More immersive visual effects.

All improvements should preserve the game's established visual identity.

---

**Document Status:** Active  
**Project:** Startup City Builder  
**Last Updated:** December 2026
