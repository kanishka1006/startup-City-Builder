# Startup City Builder – AI Coding Guidelines

**Project:** Startup City Builder  
**Language:** Python 3.12  
**Game Library:** Pygame 2.6.1  
**Status:** Active Development  
**Last Updated:** December 23, 2026

---

## 1. Project Overview

Startup City Builder is a 2.5D city-building simulation game developed using Python and Pygame.

The goal is to create a polished, visually detailed startup city with buildings, roads, pathways, landscaping, economic systems and interactive gameplay.

AI coding assistants must understand the existing project before making changes.

## 2. General Coding Rules

1. Follow clean and readable Python coding practices.
2. Use meaningful variable, function and class names.
3. Avoid unnecessary code duplication.
4. Keep functions focused on specific responsibilities.
5. Use consistent formatting and indentation.
6. Prefer simple and maintainable solutions.
7. Avoid introducing unnecessary dependencies.
8. Preserve the existing project architecture.

## 3. Understand Before Modifying

Before changing any code:

- Inspect the relevant files.
- Understand how the existing functionality works.
- Identify dependencies between systems.
- Check whether the requested feature already exists.
- Explain the proposed changes before major modifications.

Never modify code blindly.

## 4. Protect Existing Functionality

This is one of the most important project rules.

- Do not rewrite the entire game unnecessarily.
- Do not remove existing working features.
- Do not replace detailed artwork with basic placeholders.
- Do not change game mechanics without understanding their effects.
- Avoid unrelated modifications.
- Preserve existing building placement and economy behaviour.
- Maintain compatibility with the existing Pygame implementation.

If a change could break an existing feature, explain the risk before proceeding.

## 5. Visual Design Guidelines

The game must maintain its established 2.5D/isometric-inspired visual direction.

AI assistants must:

- Preserve detailed building artwork.
- Maintain consistent lighting and shadow direction.
- Use appropriate depth and perspective.
- Maintain consistent building proportions.
- Preserve road and pathway appearance.
- Maintain the quality of landscaping.
- Avoid plain coloured rectangles as final building artwork.
- Keep the interface clean and readable.

New visual elements must match the existing art style.

Refer to `DESIGN.md` for visual requirements.

## 6. Project Structure Guidelines

Follow the existing modular structure.

Current modules include:

- `main.py` – Main game entry point and current gameplay coordination.
- `config/settings.py` – Shared game configuration.
- `buildings/building_data.py` – Building names, costs and income.

Future modules may be introduced when necessary.

Do not create unnecessary folders or files.

Refer to `ARCHITECTURE.md` before making structural changes.

## 7. Game Development Guidelines

When implementing new features:

1. Understand the feature requirements.
2. Inspect the existing implementation.
3. Identify the files that need modification.
4. Plan the smallest suitable change.
5. Implement the feature.
6. Test the game.
7. Verify that existing features still work.
8. Report the changes and any remaining issues.

Avoid implementing multiple unrelated features in one change.

## 8. Testing Requirements

After important code modifications:

- Run the game.
- Check for Python errors.
- Test the new functionality.
- Verify existing gameplay.
- Check building placement and validation.
- Verify economy calculations when affected.
- Check visual rendering.
- Look for unexpected performance issues.

Do not claim a feature is tested unless it has actually been tested.

## 9. Debugging Guidelines

When an error occurs:

1. Identify the exact error.
2. Find the root cause.
3. Inspect the relevant code.
4. Explain why the error occurred.
5. Apply a targeted fix.
6. Test the fix.

Avoid temporary workarounds when a proper solution is possible.

## 10. Code Refactoring Guidelines

Refactoring must improve code quality without changing intended gameplay behaviour.

- Move code gradually into appropriate modules.
- Preserve existing functionality.
- Avoid unnecessary rewrites.
- Keep imports organized.
- Avoid circular dependencies.
- Test after every significant refactoring change.

## 11. Git and Version Control

Follow these practices:

- Keep changes focused.
- Use meaningful commit messages.
- Check `git status` before committing.
- Do not commit unnecessary temporary files.
- Push stable changes to the `main` branch.
- Never overwrite or discard existing work without permission.

## 12. Documentation Guidelines

Maintain these six essential project documents:

1. `PROJECT_WORKFLOW.md`
2. `PRD.md`
3. `DESIGN.md`
4. `ARCHITECTURE.md`
5. `AGENTS.md`
6. `README.md`

Whenever a document is modified:

- Update its Last Updated date.
- Use the actual date of modification.
- Keep the information consistent with the current implementation.
- Do not document planned features as completed features.

## 13. Important Restrictions

AI coding assistants must not:

- Rewrite the entire project without approval.
- Delete existing working functionality.
- Introduce unnecessary frameworks.
- Add database or authentication systems without a requirement.
- Change the visual direction without approval.
- Make large architectural changes without explaining them.
- Claim that untested code works.
- Commit or push changes without the user's approval.

## 14. Final Principle

**Understand the existing code. Make small changes. Preserve working features. Test continuously. Improve without breaking.**

The priority is to build a stable, attractive, maintainable and complete Startup City Builder game.

---

**Document Status:** Active  
**Project:** Startup City Builder