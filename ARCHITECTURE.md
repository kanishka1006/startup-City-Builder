# Startup City Builder – Software Architecture

**Project:** Startup City Builder  
**Version:** 1.0  
**Status:** Active – In Development  
**Language:** Python 3.12  
**Game Library:** Pygame 2.6.1

---

## 1. Architecture Overview

Startup City Builder follows a modular game architecture.

The game is developed using Python and Pygame. Its main entry point is `main.py`, which currently manages the core game execution and coordinates different gameplay systems.

The project is gradually being divided into separate modules to improve readability, maintainability and future development.

## 2. Current Project Structure

The following files and modules have been created and confirmed:

```text
StartupCityBuilder/
│
├── main.py
│
├── config/
│   ├── __init__.py
│   └── settings.py
│
├── buildings/
│   ├── __init__.py
│   └── building_data.py
│
├── PROJECT_WORKFLOW.md
├── PRD.md
├── DESIGN.md
└── ARCHITECTURE.md
```

Other project files and folders may exist in the repository.

## 3. Main Application

### main.py

`main.py` is the main entry point of the game.

Its current responsibilities include:

- Initializing Pygame.
- Creating the game window.
- Managing the main game loop.
- Processing player input and events.
- Managing gameplay and building interactions.
- Coordinating rendering.
- Updating the economy and city statistics.
- Displaying the HUD.

As modularization progresses, suitable responsibilities will gradually move into separate modules.

## 4. Configuration Module

### config/settings.py

This module stores shared game configuration values.

Examples include:

- Window width and height.
- Grid dimensions.
- Cell size and grid offsets.
- HUD colours.
- Font sizes.
- Frames per second.
- Game title.

**Purpose:** Keep configuration values in one place instead of repeating them throughout the code.

## 5. Building System

### buildings/building_data.py

This module stores building-related information.

Currently, it contains:

- Building costs.
- Building names.
- Building income values.

The building system supports different building categories, including business buildings, technology facilities and infrastructure.

Future building-related modules may handle:

- Building rendering.
- Building upgrades.
- Unlock requirements.
- Building animations.

## 6. Core Gameplay Systems

The game currently includes the following systems. Their implementation is primarily coordinated through `main.py` and will be separated into modules gradually.

### 6.1 Grid System

Responsible for:

- Maintaining the city grid.
- Representing occupied and empty cells.
- Mapping building positions.
- Supporting multi-tile building footprints.

### 6.2 Building Placement System

Responsible for:

- Selecting buildings.
- Checking available space.
- Validating building boundaries.
- Preventing overlapping placements.
- Handling multi-tile buildings.
- Tracking building origins.

### 6.3 Economy System

Responsible for:

- Managing player money.
- Deducting building costs.
- Generating periodic income.
- Updating city statistics.
- Calculating total city income.

### 6.4 Environment System

Responsible for:

- Grass and terrain rendering.
- Roads and automatic road connections.
- Pathways.
- Trees and landscaping.
- Streetlights and decorations.
- Shadows and depth effects.

### 6.5 User Interface System

Responsible for:

- Displaying the HUD.
- Showing money and city statistics.
- Displaying building information.
- Showing selected building information.
- Presenting gameplay controls.

## 7. Main Game Loop

The game follows the standard Pygame game-loop approach.

The main loop repeatedly performs these operations:

1. Process player input and game events.
2. Update gameplay state.
3. Update economy when required.
4. Render the environment and buildings.
5. Render the HUD.
6. Update the display.
7. Maintain the target frame rate.

The loop continues until the player exits the game.

## 8. How Game Systems Work Together

The following diagram represents the current high-level architecture.

```text
                 START GAME
                     |
                     v
                  main.py
                     |
          Initialize Pygame
                     |
                     v
                Main Game Loop
                     |
          +----------+----------+
          |          |          |
          v          v          v
        Input     Gameplay    Rendering
          |          |          |
          v          v          v
       Building   Grid and   Environment
       Selection  Placement  and Buildings
                     |
                     v
                  Economy
                     |
                     v
               City Statistics
                     |
                     v
                   HUD
```

## 9. Planned Modular Architecture

As the project grows, we intend to move suitable responsibilities into separate modules.

The proposed structure is:

```text
StartupCityBuilder/
│
├── main.py
│
├── config/
│   ├── __init__.py
│   └── settings.py
│
├── buildings/
│   ├── __init__.py
│   ├── building_data.py
│   └── building_renderer.py
│
├── systems/
│   ├── __init__.py
│   ├── grid.py
│   ├── economy.py
│   └── placement.py
│
├── environment/
│   ├── __init__.py
│   ├── terrain.py
│   ├── roads.py
│   ├── trees.py
│   └── decorations.py
│
├── ui/
│   ├── __init__.py
│   ├── hud.py
│   └── build_menu.py
│
├── assets/
│   ├── images/
│   ├── sounds/
│   └── fonts/
│
└── tests/
    ├── test_grid.py
    └── test_economy.py
```

This is a proposed architecture, not a requirement to create every file immediately.

## 10. Architecture Principles

All future code changes should follow these principles:

1. Keep each module responsible for a clear task.
2. Avoid unnecessary dependencies between modules.
3. Use shared configuration values from `config/settings.py`.
4. Keep building metadata separate from rendering logic.
5. Avoid duplicate code.
6. Use clear and meaningful variable and function names.
7. Preserve existing gameplay behaviour during refactoring.
8. Test the game after important structural changes.
9. Move code gradually instead of rewriting the entire application.
10. Keep the architecture easy to extend.

## 11. Future Architecture Improvements

Possible future additions include:

- Separate building rendering.
- Independent economy management.
- Dedicated grid and placement modules.
- Independent environment rendering.
- Separate UI components.
- Automated tests.
- Save/load management.
- Game progression and unlock systems.

These improvements will be introduced only when they become useful.

## 12. Final Architecture Goal

The goal is to transform Startup City Builder into a well-organized, modular and maintainable Pygame application.

The architecture should support future features without making the existing game unnecessarily complicated.

**Core Principle: Modularize gradually, preserve functionality and keep the game working.**

---

**Document Status:** Active  
**Project:** Startup City Builder  
**Last Updated:** December 2026
