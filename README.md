# 3D Godot Dungeon Game

A simple **3D dungeon-style game environment built using the Godot Engine**.  
This project demonstrates scene composition, modular asset design, and basic player movement in a 3D world.

The environment contains various dungeon props such as barrels, chests, candles, pillars, walls, floors, and coins that are assembled into an explorable scene.

---

## Features

- 3D dungeon environment
- Modular scene assets
- Player movement controller
- Reusable environment objects
- Organized Godot project structure

---

## Tech Stack

- **Godot Engine (4.x)**
- **GDScript**
- 3D Scenes (`.tscn`)
- Imported 3D models (`.glb`)

---

## Project Structure


3D_Game_Godot
│
├── project.godot # Godot project configuration
├── main.tscn # Main game scene
│
├── scenes/ # Environment assets
│ ├── barrel.tscn
│ ├── candle.tscn
│ ├── ceiling.tscn
│ ├── chest.tscn
│ ├── coin_stack.tscn
│ ├── floor_wood.tscn
│ ├── pillar.tscn
│ ├── wall.tscn
│ └── wall_doorway.tscn
│
└── addons/
└── proto_controller/ # Player movement controller
├── proto_controller.gd
└── proto_controller.tscn


---

## Setup Instructions

### 1. Install Godot
Download Godot from the official website:

https://godotengine.org/download

Use **Godot 4.x**.

### 2. Clone the Repository

```bash
git clone https://github.com/lancevuu/3d_godot_game.git
cd 3d_godot_game
3. Open the Project

Open Godot

Click Import Project

Select the project.godot file

Run the main scene

Learning Goals

This project was created to practice:

Building 3D environments in Godot

Scene instancing and modular asset design

Structuring a scalable Godot project

Implementing a basic player controller
