# Unity Games

A collection of game development projects, prototypes, and experiments built with Unity and C#.

This repository consolidates **16 projects**, preserving their individual folders, assets, settings, and development history.

## Projects

| Project | Description |
|---|---|
| [3DHoleMobGame](projects/3DHoleMobGame/) | 3D game project |
| [Character-Animation](projects/Character-Animation/) | Character animation project |
| [Delivery-Driver](projects/Delivery-Driver/) | 2D delivery driving game |
| [GOW](projects/GOW/) | Game project |
| [KitchenCaos](projects/KitchenCaos/) | Game project |
| [MarchingSquares](projects/MarchingSquares/) | Marching Squares project |
| [MultiplayerTest](projects/MultiplayerTest/) | Multiplayer experiment |
| [Project1](projects/Project1/) | Introductory Unity and C# project |
| [RunnerTest](projects/RunnerTest/) | Runner game experiment |
| [SnakeGame](projects/SnakeGame/) | Snake game |
| [Snow-Boarder](projects/Snow-Boarder/) | Snowboarding game |
| [SpaceSurvivors](projects/SpaceSurvivors/) | Space survival game |
| [TPShooter](projects/TPShooter/) | Third-person shooter |
| [UnityProjects](projects/UnityProjects/) | Unity projects collection |
| [Vampire-Survival](projects/Vampire-Survival/) | Vampire survival game |
| [space-shooter](projects/space-shooter/) | Space shooter game |

See [CATALOGO.md](CATALOGO.md) for the complete project catalog.

## Featured Projects

### Delivery-Driver

A 2D delivery game featuring:
- Vehicle movement and steering.
- Package collection and customer deliveries.
- Speed boosts and repair zones.
- Collision-based speed reduction.
- Following camera.

[View project](projects/Delivery-Driver/)

### Project1

An introductory Unity project demonstrating a basic C# MonoBehaviour and a Hello World message in the Unity Console.

[View project](projects/Project1/)

## Technologies

- Unity
- C#
- Git

Some projects use Unity 2021.3.16f1. Check each project's `ProjectSettings/ProjectVersion.txt` for its specific version.

## Repository Structure

```text
Unity-Games/
├── README.md
├── CATALOGO.md
├── MIGRATION-MANIFEST.json
└── projects/
    ├── 3DHoleMobGame/
    ├── Character-Animation/
    ├── Delivery-Driver/
    ├── ...
    └── space-shooter/
```

## Organization and Migration

- Each project remains in its own directory.
- Original source repositories were preserved as migration references.
- Git history was imported using `git subtree`.
- The migration manifest records the imported projects and their origins.
- The original project copies are retained until migration verification is complete.

## Running Projects

Projects with Unity source files should be opened using Unity Hub.

Some projects may require specific Unity Editor versions or dependencies.

Projects containing an `index.html` file may have web entry points, but browser demonstrations require a compatible web build and hosting configuration.

## Repository Visibility

This repository is configured as private. Review its visibility separately before any public release.

---

[GitHub Profile](https://github.com/WellyngtonMolinari)
