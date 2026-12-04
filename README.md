# HCI-Drone-Project

This is a proof of concept, since we cannot get a physical drone to put this on. We are instead showing that the technologies required individually will work, and therefore if one were to get an actual drone, they would be able to get the same results in 3d space. 

Note: Most of the current code is AI generated, but the ideas themselves come from us.

## Milestone Implementation Summary

The status reports document how the project developed from an initial feasibility study into a working 3D drone-control prototype.

### Milestone 1 - Project setup and feasibility

The team created the GitHub repository and began selecting the technology stack. Documentation work focused on researching the tools and collecting video material for possible drone training. The main open decision was whether the project should use a physical drone or a simulation, so implementation was limited to preparing the codebase and exploring possible approaches. The video team also began considering a Blender mockup for a future 3D presentation.

### Milestone 2 - 2D digital prototype

The project scope changed from a physical implementation to a digital simulation. The team implemented the first 2D grid demo so the drone-control concept could be demonstrated, and documented the design and tools used to build it. Work on a 3D version began alongside the 2D prototype, while the video team edited a demo of the initial implementation.

### Milestone 3 - Natural-language commands and route planning

The 2D prototype was expanded beyond single-direction commands. Users could give destination-based commands such as moving to the center or a map corner, and the drone used Dijkstra's algorithm to route around obstacles. The team also improved voice-command handling by accounting for similar recognized words and batching speech results so commands were less likely to be missed or delayed. Documentation and demonstration videos were updated to cover these new behaviors.

### Milestone 4 - 3D airspace and final feature expansion

The 2D implementation was upgraded into a 3D airspace so the drone could move vertically and be tested with more complex obstacles and commands. The implementation added multi-level navigation, vertical path planning, and command variations for altitude movement while the team optimized routing for the added processing work. The README and project procedures were expanded for the 3D environment, and the video work shifted from a separate Blender mockup toward documenting the actual 3D implementation and planning usability-test recordings.

## Environments

Open `index.html` for the original 2D grid or `3d.html` for the separate 3D airspace. The navigation links switch between them. Each page starts its own environment, with its own terrain, drone position, vision memory, move count, and command chat. Reloading or switching pages starts a new session.

The 3D airspace has 7 columns, 7 rows, and 4 altitude levels. It renders with native CSS 3D transforms and requires no downloaded libraries or build step. Orbit, tilt, and zoom controls adjust the camera; the altitude map lets you inspect a level and select a destination. Camera and map inspection do not reveal terrain the drone has not observed.

Both environments use `drone-app.js` for the existing voice and typed commands, command queue, cancellation, wall detection/counting, vision memory, barrel rolls, and Dijkstra routing. In 3D, vision traces rays through the volume and routing searches six neighboring cells, replanning after each move when newly observed walls change the route. Generated terrain keeps all open cells reachable.

### 3D commands

The existing destinations, edges, step counts, wall commands, vision reports, sequences, barrel rolls, and stop commands work in 3D. A destination without a level uses the drone's current altitude; routing may change altitude to avoid walls and return to the requested level. For example, “go to the top right of the map” targets G1 at the current level, and the drone can climb over or descend under obstacles along the route.

- “Up” / “down” (also “ascend” / “descend”): move one altitude level.
- “Forward” / “backward”: move north toward row 1 / south toward row 7.
- “Left” / “right”: move west toward column A / east toward column G.
- “Ascend two levels” / “fly down one level”: move by a level count.
- “Go to level 4”: route to that altitude above the current horizontal position.
- “Go to G7 level 3” / “go to D4 L2”: route to a full 3D coordinate.
- “Go to the ceiling” / “go to the ground”: route to the nearest reachable cell on the top or bottom level.
- “Ascend until a wall”: stop before the first wall or altitude boundary.
- “Go right then go to level 4”: execute a command sequence.

The 3D drone holds a fixed north-facing heading. A bright arrow on its 3D model and an upward arrow on its layer-map cell mark its nose. The heading label and button labels explain forward/backward; orbiting the camera changes the view while the heading stays north. Compass commands such as “north” and “south” also work. In the separate 2D environment, “up” / “down” keep their original map movement. Levels run from 1 (ground) to 4 (ceiling).

Microphone commands use the existing browser speech-recognition integration. Use Chrome or Edge, allow microphone access, and serve the project on localhost or HTTPS if your browser restricts microphone access for local files. Typed commands and manual controls work without a microphone.

### Verification

Run `node --test tests/drone.test.cjs` (Node.js 18 or newer). The suite covers the original 2D behavior and 3D routing against an independent breadth-first oracle, vertical occlusion, discovery and replanning, command compatibility, altitude controls, map selection, speech result deduplication, cancellation, and generated-terrain connectivity.
