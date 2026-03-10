# Top-Down Shooter

A top-down shooter built in **Unity** with **C#**, developed as part of a game development course at Penguin Academy. This project builds on core shooter mechanics and introduces more advanced systems: procedural map generation, multi-level progression, and event-driven spawn control.

---

## Gameplay

- Top-down perspective shooter
- Multiple levels with increasing complexity
- Procedurally generated maps — no two runs are the same
- Wave-based enemy spawning with controlled spawn events
- Scene and level management system

---

## Technical Features

### Procedural Map Generation
Maps are generated **procedurally at runtime**, creating varied layouts for each playthrough. The generation system controls corridor placement, room sizing, and navigable space to ensure the map is always playable.

### Multi-Level Scene Management
A scene management system handles **transitions between levels**, preserving game state and progressively increasing difficulty as the player advances.

### Event-Driven Spawn System
Enemy spawning is controlled through a **custom event system** — spawn triggers are tied to game events (room entry, timer, enemy count) rather than hardcoded timers, allowing flexible level design.

### Enemy AI & Wave System
Enemies use **pathfinding** to chase the player and are spawned in controlled waves that scale with level progression.

---

## Stack

- **Engine:** Unity
- **Language:** C#

---

## Context

This project was developed as part of a Unity game development curriculum at **Penguin Academy**, designed to teach intermediate game systems after students had mastered the basics. It demonstrates how procedural generation, scene architecture, and event-driven design come together in a complete game.

---

## Author

**Alejandro Arriola**
Game developer and programming educator.
GitHub: [@alevarriola](https://github.com/alevarriola)
