# Repository research and integration report

Bharat Motorverse (formerly Lane Rush Bengaluru), 28 December 2026. Licences and credits are in `THIRD_PARTY_NOTICES.md`.

## Result
No code from the eight repositories was added. three.js was already the renderer and stays. The game already had working
vehicle physics, routing and an offline map, so swapping them for general libraries would have added size or a server
without fixing a fault. Three gaps the research pointed to were filled with original code: human-like traffic,
traffic police and body animation.

## Comparison and decisions

| Repository | Licence | What it offers | Decision | Reason |
|---|---|---|---|---|
| three.js | MIT | Renderer | **Kept at r170** (latest is r188) | The lighting and weather change three.js shader internals. An upgrade needs its own test round |
| OSM2World | MIT | OpenStreetMap to 3D, Java | Rejected for now | Offline Java tool. The game builds its streets and buildings from a 1.4 MB city file. Worth trying for a second city |
| cannon-es | MIT | Rigid-body physics | Rejected | Last commit January 2024. Would replace vehicle and flight handling that works |
| Valhalla | MIT | Routing server, C++ | Rejected | Needs a hosted server and breaks offline play. The in-game router answers in about 1.4 ms |
| MapLibre GL JS | BSD 3-Clause | Vector-tile maps | Rejected | Needs a tile source and network. The game has its own offline map |
| three-pathfinding | MIT | Navigation meshes | Later | Small and suitable, but people already follow the pavement network. Useful once interiors or plazas exist |
| OpenCity | None found | Browser city game | Reference only | Without a licence, reuse is not allowed |
| drivesim | None found | Traffic simulator | Reference only | Same. Its README names the IDM and MOBIL models; ours is written from the published papers |

## Built in this round
1. **Traffic**: IDM for following and braking, MOBIL for lane changes.
2. **Traffic police**: notices offences, sends a patrol, issues a fine, can be escaped, and can be switched off in Options.
3. **Animation**: walk and run cycles made in Blender 5.3.1; two-wheeler rider posed with inverse kinematics.
4. **Megha Hills**: separate hill region with cliffs, waterfall, wind-blown plants and a summit run.
5. **Motorverse Jobs**: 60 job types, offers to accept or decline, ratings, career and business. Uses the in-game router.

6. **Eight cities**: Bengaluru, Delhi, Mumbai, Hyderabad, Chennai, Jaipur, Lucknow and Chandigarh, each about 5 by 5 km of real streets, with local signs, landmarks, missions, jobs and weather.

Hunger and health were removed on request.

## Version 3.1: free roam, takeovers and energy
Built into the existing walking, traffic, police, shop and save code (`roam.js`, `fuel.js`, `shn.js`, patches `up32`, `up33`). No second physics or input engine.

- **On foot:** camera-relative movement, run, jump, free look, doors that open, step-out and sit-down animation.
- **Vehicles:** parked, left-behind and driven ones, with a wheel of choices (enter, take over, inspect, details, ride along in autos and buses). Security classes, locks, drivers who may resist, witnesses, recent-vehicle history.
- **Refused:** police vehicles, your own business drivers, and any takeover during a job.
- **Wanted levels 1 to 5:** 0, 1, 2, 3 and 5 units (4 on phones). Officers chase on foot. Hiding lowers the level one step at a time; changing vehicle unseen helps.
- **Energy:** petrol, diesel, CNG and electric with own capacity and use. An empty tank cuts the engine and the vehicle coasts.
- **Emergency supply:** one-use cans, cylinders and charging packs, 3 of each at most, only below 8%, never the wrong kind. A fuel van can be called.
- **Stations:** four fictional companies with different fuel mixes and prices in every city.
- **Saved:** position, current and left vehicles, fuel, supplies, wanted level, money and jobs, for each city.

- **3.2:** Get out works at any speed and with a passenger aboard, a Snatch button from the driving seat, fist fights, robbing (`fight.js`, `up34`). Stylised, no blood; school-run and other job passengers are never targets.

Not built: sitting in the front passenger seat of private cars, entering buildings, and detailed interiors seen from outside. Not yet tested on a physical phone.

## Version 3.3: weapons, gangs, roadblocks, phone and story chapter 1
First playable slice of the open-world brief. Same engine, same save, no new library and no third-party asset (`guns.js`, `chase.js`, `story.js`, `phone.js`, patch `up35`). All models, names, characters and dialogue are original. Backup of 3.2: commit c64159a.

- **Weapons:** bat and three fictional guns with ammunition, magazines, reload and aim lock; vest, ducking, cover behind vehicles. Stylised, no blood. Job passengers cannot be targeted.
- **Gangs:** three gangs hold corners in each city, fight back, and pay when a corner is cleared.
- **Police:** roadblock and helicopter from wanted level 4, armed officers from level 4.
- **Phone:** missions, jobs, map, messages, contacts (car delivery, fuel van), market, clothes, garage, wallet, business, radio, weather.
- **Story:** six missions, subtitles, objectives, checkpoints, retry, replay, two endings.

Tested in a headless browser: the whole story in Bengaluru, Mumbai, Jaipur and Lucknow by script (the script moves the player between places, so it proves the logic, not the difficulty), 120 of 120 jobs, 60 of 60 passenger trips, saves from 3.2 load, no button overlaps at 6 screen sizes, WebKit runs. Step cost 0.56 to 0.67 ms.

Not built yet: interiors, Kolkata, Pune, Ahmedabad and Kochi, swimming, climbing, ambulance and fire engine, side heists. Not tested on a physical phone.

## Files changed
Published: `play/index.html`, `play/sw.js`, `lane-rush.apk`, `index.html`, and the two documents.
Source modules: `jobs.js`, `hills.js`, `police.js`, `layout.js`, `foot.js`, `garage.js`, `geo.js` and the build patches `up25` to `up29`.

## Measured results
Measured in a headless browser with software rendering. These compare builds; they are **not** phone frame rates.

| Traffic | Before | After |
|---|---|---|
| Hard brakes per 1,000 samples | 20 to 21 | 2.2 to 4.3 |
| Vehicle overlaps, same measure | 2.71 | 0 to 0.08 |
| Mean jerk (m/s³) | 6.9 to 7.8 | about 2.4 |
| Average speed (km/h) | 30 to 32 | 32 to 34 |

| Cost, Low quality | Value |
|---|---|
| Game logic per step, city | about 0.5 ms |
| Game logic per step, hills | about 0.26 ms |
| Triangles, city view | about 250,000 |
| Triangles, hill view | 550,000, reduced from 670,000 |

## Remaining work
- Test on real iPhones and Android phones, especially Megha Hills on older ones.
- Roads are flat: flyovers, underpasses and railway crossings are not built. Two-way divided roads are drawn as one street.
- Outer Jaipur and outer Delhi streets come from a simplified network, so some have no name and slightly straightened bends.
- A few vehicles can still cross late on very short street pieces inside junctions.
- Before commercial use: professional trademark search, licensed radio, and a confirmed source for the sky photographs.
