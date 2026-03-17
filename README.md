* # JMaze - Java Maze Exploration Game

![Java](https://img.shields.io/badge/Language-Java-orange.svg) 
![Status](https://img.shields.io/badge/Status-Academic_Project-blue.svg)
![EPFL](https://img.shields.io/badge/School-EPFL-red.svg)

> **JMaze** is a single-player exploration game developed as a first-year project at **EPFL**. Navigate through a dynamic labyrinth, manage your health, and survive boss fights.

---

##  The Gameplay
The player must progress through several connected areas, fight enemies, and collect items to ultimately defeat a boss and escape the maze.

![Enregistrementdelcran2026-03-1716 09 52-ezgif com-resize-2](https://github.com/user-attachments/assets/ddfe7e66-4285-43a5-ad0e-a6551220a504)

### Key Features
- **Dynamic Exploration:** Progressive unlocking of paths and obstacles.
- **Combat System:** Integrated damage logic with immunity frames and "vanish" animations.
- **Dynamic Layout:** The maze is generated dynamically, ensuring replayability.
- **Visual Feedback:** Health bars, blinking effects, and animations for intuitive UX.

---

##  Technical Implementation
*Note: The source code is private to comply with EPFL academic integrity rules. This repository serves as a technical showcase.*

- **Language:** Java
- **Core Logic:** Object-Oriented Programming (OOP) with shared damage/health interfaces for all entities (Player, Enemies, Rocks).
- **Design:** Modular area system with portal-based navigation.

### Mechanics & Entities
| Entity | Behavior |
| :--- | :--- |
| **LogMonster** | Contact-based damage, tracking. |
| **Boss** | Multi-phase: Teleportation + Fire projectile waves. |
| **Rocks** | Destructible obstacles with varying durability (1-3 hits) and loot drops. |
| **Items** | Pickaxe (permanent), Keys (inventory), Hearts (healing). |

---

##  Controls & Setup

The game is launched from the `Play` class. 

- **Movement:** `↑` `↓` `←` `→` (Arrow Keys)
- **Interact / Portals:** `E`
- **Attack (Pickaxe):** `SPACE`
- **System Reset:** `R`

---

##  What I Learned
* **OOP Principles:** Managing complex interactions between multiple entity types using inheritance and interfaces.
* **State Management:** Handling player states (immunity, health, inventory) and boss phases.
* **Git Collaboration:** Successfully developed and versioned with a partner.
