# Robot Factory Assembly Line

Interactive Graphics course project built with Three.js and JavaScript.

## Project

The project is a real-time multi-room robot factory. It contains an assembly line, storage room, control room, inspection/service room, fabrication lab, and testing chamber. Hierarchical robot arms perform pick-and-place operations, production objects move on a conveyor, a drone inspects and transports samples, a dog-style quadruped logistics robot moves around the factory, and a technician works in the control room.

All models and animations are authored in JavaScript. No imported animations are used.

## Course Requirements

- **Hierarchical models:** robot arms, technician body, drone, quadruped logistics robot, walking avatar, sliding doors, and grouped factory objects.
- **Lights and textures:** hemisphere, directional, point, and spot lights; procedural color, bump, normal, and roughness textures; metal, glass, rubber, emissive, and shader materials.
- **User interaction:** pause/resume, speed slider, day/night toggle, lamp toggle, machine/scanner/drone toggles, camera presets, room navigation, minimap, walk mode, door/cable interaction, and OrbitControls.
- **Animations:** robot keyframes, conveyor movement, scanner/press flow, drone route, quadruped route/gait, sliding doors, technician idle motion, lights, and mass-spring cable simulation.

## Run Locally

Start a local web server from the project root:

```bash
python -m http.server 5173
```

Open:

```text
http://127.0.0.1:5173
```

Repository:

```text
https://github.com/SapienzaInteractiveGraphicsCourse/final-project-robot_factory
```

Live demo:

```text
https://sapienzainteractivegraphicscourse.github.io/final-project-robot_factory/
```

The project is executable on GitHub Pages because it uses relative paths and local library files.

## Controls

- `Pause` / `Resume`: stop or continue the animation loop.
- `Night`: switch between day and night lighting.
- `Lamp Off`: toggle the inspection lamp and factory ceiling lights.
- `Machines Off`: stop production-line timing.
- `Scanner Off`: show or hide the scanner.
- `Drone Off`: show or hide the drone system.
- `Robot 1x`: cycle robot speed.
- `Camera A`: cycle camera presets.
- `Walk Mode`: enter keyboard navigation.
- `Walk 3rd` / `Walk 1st`: switch between third-person avatar control and first-person camera walking.
- `Speed`: change global animation speed.
- Room buttons and minimap: move between factory rooms.

Walk mode keyboard controls:

- `W` / `ArrowUp`: move forward
- `S` / `ArrowDown`: move backward
- `A` / `D`: strafe left/right
- `Q` / `E` or left/right arrows: turn
- `Shift`: walk faster
- `F`: open a nearby door or trigger the mass-spring cable

## Libraries

The required library files are included locally in the repository:

- Three.js 0.164.1: `vendor/three/three.module.js`
- OrbitControls: `vendor/three/examples/jsm/controls/OrbitControls.js`
- Three.js license: `vendor/three/LICENSE`

The import map in `index.html` points to these local files, so the project does not depend on a CDN.

## Documentation

The official technical documentation and user manual are in:

- `docs/project_documentation.pdf`

The documentation describes the environment, libraries, technical implementation, interactions, animations, and project scope.

## Main Files

- `index.html`: canvas, controls, HUD, and import map.
- `src/main.js`: Three.js scene, models, materials, lights, animation loop, interactions, and simulation.
- `src/styles.css`: full-screen UI and responsive layout.
- `vendor/three/`: local Three.js library files.
- `docs/project_documentation.pdf`: final documentation and user manual.

## Team

- Hamza: factory environment, layout, textures, lighting, and scene polish.
- Marco: robot hierarchy, robot details, and pick/place animation.
- Leo: conveyor, drone, production objects, scanner/press flow, and moving production systems.
- Edo: interactions, cameras, UI controls, room navigation, documentation, and final polish.

## Scope Limits

The project uses real-time WebGL rasterization. It does not implement a full ray tracer, path tracer, global illumination solver, full rigid-body engine, cloth simulation, or fluid simulation. Instead, it uses real-time techniques such as shadow maps, PBR-style materials, transparent materials, procedural animation, and a focused mass-spring cable simulation.
