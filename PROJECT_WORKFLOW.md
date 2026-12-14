# Startup City Builder – Project Workflow

## 1. Project Overview

**Project Name:** Startup City Builder  
**Technology:** Python 3.12, Pygame 2.6.1  
**Project Type:** 2.5D Isometric-Style City Building Simulation Game

Startup City Builder is a city-building game where players develop their own startup ecosystem by constructing offices, research facilities, technology campuses, roads, pathways and other infrastructure.

The objective is to create a visually attractive and interactive startup city while managing resources, finances and city development.

## 2. Project Vision

Our goal is to develop a polished, professional and engaging city-building game.

The game should include:

- Attractive 2.5D/isometric-style visuals.
- Detailed startup and technology buildings.
- Roads, pathways, trees and environmental decorations.
- Smooth building placement and interactions.
- Economy and resource management.
- Employees, users, innovation and reputation systems.
- Future animations, vehicles and people.
- Save/load functionality.
- Clean and user-friendly interfaces.

**Important:** The game should not look like a basic grid with coloured rectangles. We want detailed buildings, realistic shadows, depth, landscaping and a professional city environment.

## 3. Selected Development Prompts

We will use the following 10 prompts throughout development.

### 1. PRD Creation

Define the game's requirements, objectives, features and expected functionality.

### 2. DESIGN.md

Document the visual direction, colours, UI design, building styles and overall game experience.

### 3. ARCHITECTURE.md

Document the project structure, modules, responsibilities and how different game systems communicate.

### 4. AGENTS.md – Coding Rules

Establish coding standards, naming conventions, file organization and rules for modifying existing code.

### 5. Implementation Planning

Break large features into small, manageable development tasks.

### 6. Feature Development

Guide the development of new game mechanics and features without unnecessarily affecting existing functionality.

### 7. Testing and QA

Test individual systems, gameplay mechanics, building placement, economy and overall stability.

### 8. Debugging and Root Cause Analysis

Identify the actual cause of bugs before implementing fixes.

### 9. Code Review and Refactoring

Improve readability, modularity, performance and maintainability while preserving existing functionality.

### 10. Final Project Audit

Review the complete project for bugs, incomplete features, performance issues and release readiness.

## 4. Development Rules

All development must follow these principles:

1. Understand the existing code before modifying it.
2. Never rewrite working systems unnecessarily.
3. Make small and controlled changes.
4. Test the game after important changes.
5. Keep files and modules properly organized.
6. Avoid duplicate code and unnecessary complexity.
7. Maintain the existing visual quality.
8. Document important systems and decisions.
9. Fix root causes instead of applying temporary workarounds.
10. Keep the project compatible with Python and Pygame.

## 5. Project Architecture

We will gradually organize the project into modules.

Planned structure:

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
├── tests/
│   ├── test_grid.py
│   └── test_economy.py
│
├── requirements.txt
├── README.md
└── PROJECT_WORKFLOW.md
```

This is a planned structure. We will create and move files gradually, only when needed.

## 6. Testing Strategy

After implementing a feature, verify:

- Does the game launch successfully?
- Does the new feature work correctly?
- Do existing features still work?
- Are there any errors or unexpected behaviours?
- Does the visual appearance remain consistent?
- Does the feature affect performance?

## 7. Development Approach

We will follow this development cycle:

1. Understand the requirement.
2. Inspect the existing implementation.
3. Plan the smallest suitable change.
4. Implement the feature.
5. Run and test the game.
6. Fix any problems.
7. Review the code.
8. Commit and push stable changes to GitHub.

## 8. Important Project Principle

**Build gradually, test continuously and preserve existing progress.**

Our priority is not simply to add more features. It is to build a complete, stable, visually impressive and well-organized game that we understand and can confidently explain.

---

**Document Status:** Active  
**Project:** Startup City Builder  
**Last Updated:** December 2026
