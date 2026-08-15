# Wild Escape Runner — Project Overview

## 1. Project Summary

Wild Escape Runner is a 3D endless runner game being developed for Android and iOS using Unity and Blender.

The project is being developed by a small team with the goal of creating an original endless runner experience featuring multiple environments, playable characters, rides, environment-specific obstacles, collectibles, power-ups, and seamless environment transitions.

The project is currently under active development.

## 2. Core Game Concept

The player continuously runs forward through a three-lane environment.

During the run, the player can:

* Move between three lanes
* Jump
* Slide
* Avoid obstacles
* Collect resources
* Use power-ups
* Ride environment-specific vehicles or animals
* Progress through different environments
* Unlock characters and outfits
* Earn rewards

The next environment is not manually selected during a run. The game can transition into a different environment to make each run less predictable.

## 3. Environments

The planned game contains six major environments:

1. City
2. Forest
3. Desert
4. Mountain
5. River
6. Ancient Ruins

Each environment has its own visual identity, ground design, side scenery, obstacles, collectibles, and supporting assets.

### City

Planned elements include:

* Roads
* Buildings
* Sidewalks
* Vehicles
* Street barriers
* Construction areas
* Street furniture
* Urban decorations

### Forest

Planned elements include:

* Forest ground
* Trees
* Bushes
* Rocks
* Logs
* Plants
* Fences
* Hills
* Natural scenery

### Desert

Planned elements include:

* Sand terrain
* Desert rocks
* Dunes
* Ruins
* Dry vegetation
* Desert structures

### Mountain

Planned elements include:

* Mountain terrain
* Rocks
* Cliffs
* Snow or ice areas
* Mountain vegetation
* Natural hazards

### River

Planned elements include:

* River terrain
* Water
* River banks
* Rocks
* Vegetation
* Floating elements
* Water-related hazards

### Ancient Ruins

Planned elements include:

* Stone paths
* Ancient structures
* Broken walls
* Pillars
* Gates
* Ruined buildings
* Ancient decorations

## 4. Environment Transition

One of the planned features is an unpredictable environment transition.

When a transition is triggered, the normal running environment temporarily disappears and the player enters a short transition sequence.

The transition can use a brief visual sequence before the next environment is revealed.

The next environment can be selected dynamically so that the player does not know which environment will appear next.

## 5. Characters

The game is planned to contain multiple playable characters.

Each character can have:

* A base appearance
* A premium outfit
* Character-specific visual design
* Character animations

The character models will be created separately and integrated into Unity after preparation.

The gameplay architecture is designed so that prototype characters can be replaced by production-ready character models without rebuilding the entire gameplay system.

## 6. Rides

Certain environments can contain special ride experiences.

Potential rides include:

* Horse
* Wolf
* Bicycle
* Mountain ride
* River/water ride

Rides will be implemented as separate assets and integrated into the corresponding gameplay systems.

## 7. Obstacles

Obstacles will be designed according to each environment.

Examples include:

### City

* Vehicles
* Road barriers
* Construction obstacles
* Street obstacles
* Gates

### Forest

* Fallen trees
* Logs
* Rocks
* Tree barriers
* Natural hazards

### Desert

* Rocks
* Sand barriers
* Ruined structures
* Desert hazards

### Mountain

* Rocks
* Ice obstacles
* Cliffs
* Fallen objects

### River

* Floating obstacles
* Rocks
* Water hazards
* River barriers

### Ancient Ruins

* Stone blocks
* Broken walls
* Gates
* Pillars
* Ruined structures

## 8. Collectibles

Collectibles will be used for scoring, progression, character unlocks, outfit progression, and rewards.

Different environments can have different collectible designs.

The collectible system will remain modular so that new collectible models can be added without changing the main gameplay architecture.

## 9. Power-Ups

Planned power-ups include:

* Magnet
* Shield
* Speed Boost
* Double Coins
* Score Multiplier
* Revive

Each power-up will have its own gameplay effect and visual representation.

## 10. Development Pipeline

The project follows a modular production workflow.

### Phase 1 — Unity Prototype

Prototype gameplay is created using simple placeholder objects.

Examples:

* Cube for ground
* Capsule for player
* Cube for obstacles
* Sphere for collectibles

The purpose is to establish gameplay before final assets are integrated.

### Phase 2 — 3D Asset Production

Production assets are created using Blender.

This includes:

* Environment assets
* Ground pieces
* Side scenery
* Obstacles
* Characters
* Rides
* Collectibles
* Power-ups
* Supporting assets

### Phase 3 — Unity Integration

The finished 3D assets are imported into Unity.

Prototype objects are progressively replaced with production assets.

The gameplay scripts are designed to remain independent from the visual models wherever possible.

### Phase 4 — UI and Audio

After the core gameplay and visual assets are integrated, the project will include:

* Main menu
* Character selection
* Shop
* Settings
* Pause system
* Game-over screen
* Rewards
* Mission system
* Audio effects
* Environment ambience
* Music

### Phase 5 — Optimization

The project will be optimized for mobile devices using techniques such as:

* Object pooling
* LOD
* Occlusion culling
* Texture optimization
* Mesh optimization
* Draw-call reduction
* Asset compression
* Efficient scene management

### Phase 6 — Testing

Testing will cover:

* Gameplay
* Character movement
* Environment transitions
* Obstacles
* Collectibles
* Power-ups
* UI
* Audio
* Performance
* Device compatibility
* Stability

## 11. Technology Stack

### Game Engine

Unity

### Programming

C#

### 3D Production

Blender

### Automation

Blender Python

### Version Control

Git and GitHub

### Target Platforms

Android and iOS

## 12. Why Claude Is Useful for This Project

Claude can assist the development team across multiple parts of the production workflow.

Potential uses include:

* Unity C# development
* Debugging
* Gameplay architecture
* Blender Python automation
* Procedural environment generation
* Asset preparation workflows
* Technical documentation
* Optimization suggestions
* Development planning
* Testing assistance
* Code review
* Tool and workflow automation

The goal is not to replace the development team with AI. Claude is used as a development assistant to reduce repetitive work, accelerate iteration, and help the team solve technical problems.

## 13. Current Development Status

Wild Escape Runner is currently in the development and prototyping stage.

The project is being developed incrementally, with gameplay systems and production assets being created separately before final integration.

The current development roadmap is:

1. Gameplay prototype
2. Environment asset production
3. Character production
4. Ride production
5. Obstacle production
6. Collectibles
7. Power-ups
8. UI/UX
9. Audio
10. Unity integration
11. Optimization
12. Testing
13. Mobile build

## 14. Project Goal

The long-term goal is to create a polished mobile endless runner with distinctive environments, responsive gameplay, character customization, environment-specific gameplay elements, and efficient mobile performance.

The project also aims to document the development process and selected technical components through this GitHub repository.
