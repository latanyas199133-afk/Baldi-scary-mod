# Baldi's Basics: Scary Edition

An original, independently built horror-game project inspired by the classic school-survival formula.

## Current prototype
The project currently contains a browser-playable first-person school prototype:
- first-person ray-cast school corridors
- keyboard and touch movement
- seven collectible notebooks, each protected by a three-question math check
- wrong answers increase Baldi's pursuit speed
- collectible Zesty Bar, BSoda, and Safety Scissors with usable inventory effects
- an exit door that appears after all seven notebooks are completed
- sprinting with a recovering stamina reserve and a visible low-stamina meter
- compact touch controls arranged to fit narrow phone screens
- Baldi with visible swinging arm and leg animation
- Principal patrol with sprint-attraction behavior and a temporary detention/reset response
- Bully patrol that blocks the player's route
- Playtime patrol with a five-jump jump-rope encounter, including touch-screen input
- Gotta Sweep patrols a cross-corridor and pushes the player along its route
- grid-based pursuit routing that avoids walls and solid classroom fixtures
- perspective floor tiling, aged institutional wall details, recessed corridor windows, classroom desks, storage cabinet, locker banks, a noticeboard, a drinking fountain, and wall-mounted room-identification plaques
- player collision around classroom furniture and fixtures; Baldi and the Principal also respect fixture collision, and Baldi's route search avoids blocked fixture tiles
- procedural layered horror ambience with proximity-reactive pitch, pulse, and intensity

The JavaScript syntax has been checked after the notebook and exit implementation, but the game has not yet been fully play-tested across browsers or devices. This is not yet an Android APK or Windows installer.

## Run
Open `index.html` in a modern browser. For local testing, a simple static HTTP server is recommended.

## Controls
- W / A / S / D or arrow keys: move and turn
- Shift: run
- E: collect a nearby notebook
- F: collect a nearby item
- 1 / 2 / 3: use Zesty Bar / BSoda / Safety Scissors
- Touch devices: use the on-screen movement and action controls
- Playtime encounter: press Space five times, or tap JUMP five times on touchscreens

## Development roadmap
1. First-person school prototype and initial environment pass — implemented; requires gameplay testing
2. Character animation, four additional character behaviors, and fixture-aware Baldi/Principal navigation — first pass implemented; requires gameplay testing and tuning
3. Layered horror ambience and dynamic chase tension — first pass implemented; requires audio/gameplay testing
4. School environment pass — desks, storage, lockers, noticeboard, drinking fountain, room plaques, and recessed wall windows added; distinct classroom architecture, functional doors, and a complete floor plan still needed
5. Expand the character and item roster with independently created art and audio
6. Android and Windows packaging, performance and device testing

No milestone is considered complete until it has been run and tested.

## Fan-project notice
This is an unofficial fan-made project and is not affiliated with or endorsed by Basically Games. All project code, graphics, and audio are independently created. Original game source code and proprietary assets are not included.