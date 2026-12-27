# Circumnavigation — Hilux Game

`Status: Playable` · `Leg 1: Kolkata → Siliguri` · `Platform: Browser` · `Genre: 3D driving`

> [!NOTE]
> Repository:
> `https://github.com/swayamdeepsahoo2005-stack/circumnavigation-hilux-game`

A realistic 3D browser driving game built around a planned solo car circumnavigation of the world. You start in Kolkata, drive the highway north, stop for fuel, chai and sleep, deal with tolls and police checkpoints, and watch the plains give way to tea gardens, mist and the Himalayan foothills as you approach Siliguri.

This is not a straight-line racer. The road curves, merges, climbs over flyovers and bridges, and the journey is paced so that 560 km feels like a journey — not a piece of cake.

## Overview

| | |
| --- | --- |
| Route | Kolkata → Siliguri |
| Distance | 560 km |
| Highway | NH-12 |
| Start | Kolkata — Victoria Memorial, Howrah Bridge, trams, yellow taxis |
| Along the way | NH-12 towns, Farakka Barrage, dhabas, petrol pumps, motels, tolls |
| Finish | Tea gardens, mist and Himalayan foothills near Siliguri |
| Signature vehicle | Black Toyota Hilux (Expedition) |

The long-term vision is the full circumnavigation: dynamic weather and environments, with distinctive buildings, culture, environment and people for each place, leg by leg around the world. Leg 1 is the Kolkata → Siliguri stretch.

## Features

### Graphics

- **Physically based rendering (PBR)** materials with **normal maps**, so surfaces react to light like the real thing instead of looking flat
- The car is blended into the environment lighting rather than pasted on top of it
- **Instancing** for repeated world detail (trees, props, traffic) without tanking performance
- **Volumetric clouds** and a full day–night cycle
- **Shadow maps** (2048 px on Ultra)
- **Global illumination** for bounced, natural light
- **Screen-space reflections (SSR)** — most visible on wet road in the rain
- **Particle systems** — rain spray, dust, exhaust and splash effects
- **Bloom** for headlights, signs and city glow
- **Monsoon rain** with working wipers, puddles and lightning
- Proper trees with leaves — foliage trees, palms and pines, changing as the climate cools toward Siliguri
- A **GFX** control cycles quality: Ultra / High / Off

### The road

- Wider lanes on a **divided highway** — concrete divider with hedge and reflectors, so oncoming traffic is no longer a collision lottery
- **3 lanes a side merging to 2** through towns, with slip roads where highways join
- Real **left and right turns**, curves with chevron boards, **flyovers** and **bridges** — roads meant to be driven, not an infinite straight
- Working **indicators** for lane changes and turns
- **Police checkpoints** — speeding can earn you a challan
- Indian highway traffic, tolls (free for bikes), and a route **minimap** plus a full route map

### Stops, breaks and repairs

- **Petrol pumps** with a visible refuelling sequence — you see the fuel actually going in
- **Dhabas** for a chai and snacks break, with a visible eating scene: the character sits down to chai and a thali
- **Motels** to book a room and sleep, because energy drains on a long drive
- A real **garage** for repairs — the car goes up on a lift, a mechanic works on it, and you can drag to inspect the car while it is being repaired
- A wallet, plus diesel, energy and vehicle-condition meters to manage across the leg

### Driving

- Tuned **handling** — weight, grip and steering feel per vehicle
- **4x4 mode** for rough stretches (it burns more fuel, as it should)
- **Manual and automatic** gearbox modes
- Four cameras, cycled with the CAM control:
  - **TPP** — third-person chase view
  - **FPP** — first-person from the driver's seat
  - **HOOD** — bonnet view
  - **CINE** — cinematic view
- Bikes get a visible rider who leans into corners, with handlebar steering

### Phone and map

Press **P** to pull out a functioning in-game phone:

- **Calls** — ring the crew or the mechanic, with dialogue
- **Messages** — chat threads with quick replies
- **Camera** — click pictures of the drive; screenshots land in a gallery
- **Map** — the full route you are driving, with your progress on it
- **Viewpoints** — marked scenic spots worth stopping for

## Characters and garages

At the start of the game you choose a character, and you play from that character's real garage. Every vehicle is modelled on the actual machine, in its actual colour.

### Kuller (Srijan)

| Vehicle | Type |
| --- | --- |
| Hero Xpulse 210 | Motorcycle |
| Ford EcoSport | SUV |
| Honda Activa | Scooter |

### Pondit (Soham)

| Vehicle | Type | Colour |
| --- | --- | --- |
| Honda Shine 125 | Motorcycle | — |
| Triumph Speed T4 | Motorcycle | Red and white |
| Maruti Suzuki WagonR | Hatchback | Red |
| Volkswagen Ameo | Sedan | Blue |

### Middya (Aditya)

| Vehicle | Type | Colour |
| --- | --- | --- |
| Royal Enfield Classic 350 | Motorcycle | Grey |
| Triumph Speed 400 | Motorcycle | Yellow |
| Hyundai i20 | Hatchback | — |
| Kia Sonet | SUV | Black |

### Mondal

| Vehicle | Type | Colour |
| --- | --- | --- |
| Bajaj Pulsar 125 | Motorcycle | — |
| KTM 390 Adventure | Motorcycle | — |
| Maruti Suzuki S-Presso | Hatchback | Red |
| Kia Carens | MPV | Dark blue |

### DJ Orun (Swayamdeep)

| Vehicle | Type | Colour |
| --- | --- | --- |
| Honda Aviator | Scooter | Black |
| Kia Seltos | SUV | Grey |

### Expedition

| Vehicle | Type | Colour |
| --- | --- | --- |
| Toyota Hilux | Pickup | Black, blacked-out trim |

The Hilux is the circumnavigation machine — a black double-cab, matched to reference photos, and the vehicle the full world route is planned around.

## Vehicle realism

Every vehicle carries its real-world numbers into the game: **mileage, tank size, gear count and top speed**. A 400 cc motorcycle drinks noticeably more than a 125 cc commuter, and you feel it at the pump.

| Vehicle | Mileage | Top speed |
| --- | ---: | ---: |
| Honda Shine 125 | 55 km/l | 102 km/h |
| Triumph Speed 400 | 28.5 km/l | 147 km/h |
| Honda Aviator | — | 83 km/h |
| Kia Seltos | — | 180 km/h |

Fuel burn is not a flat rate:

- Consumption **rises with speed** — cruising flat-out costs you
- **4x4 mode** burns extra fuel while it is engaged
- Tank size and mileage together decide how far each vehicle goes between pumps, so route planning differs by garage

Distance pacing is rescaled to **1 km per second at top speed**, so the 560 km leg takes real time and stops for fuel, food and sleep actually matter.

## Controls

| Action | Key |
| --- | --- |
| Steer / accelerate / brake | TBD — confirm final bindings |
| Left indicator | `Q` |
| Right indicator | `E` |
| Camera (TPP → FPP → HOOD → CINE) | `C` / CAM button |
| Phone | `P` |
| Graphics quality (Ultra / High / Off) | GFX button |
| 4x4 mode | TBD |
| Manual / automatic gearbox | TBD |
| Interact (pump, dhaba, motel, garage) | TBD |

> [!TIP]
> Rows marked TBD still need their final key bindings confirmed against the current build before this README is published.

## Tech stack

- **Browser-based 3D** — WebGL rendering in the Three.js style, no install needed
- **Static web artifact** — the whole game ships as a self-contained web build that runs in a modern browser
- PBR materials, normal maps, instancing, shadow maps, global illumination, screen-space reflections, particles and bloom, with quality tiers (Ultra / High / Off) so it scales to the machine running it

## How to play

1. Open the game in a browser.
2. Choose your character — Kuller, Pondit, Middya, Mondal or DJ Orun — or take the Hilux Expedition.
3. Pick a vehicle from that character's garage.
4. Drive Kolkata → Siliguri: watch your fuel, energy and vehicle condition, stop at pumps, dhabas and motels, mind the police checkpoints, and use the phone (`P`) for calls, photos and the route map.

## Sharing and collaborating

- The game can be shared with a **public link** for anyone to play (view-only).
- To let a friend **edit** the game, invite them as a collaborator with **Can edit** access from the game's Invite collaborators option; their edits then come back into the build.
- If this project moves to GitHub, clone it from the placeholder repository URL at the top of this README once it is replaced with the real one.

## Roadmap

- [x] Leg 1: Kolkata → Siliguri (560 km, NH-12)
- [x] Foliage trees, first-person camera, visible refuelling
- [x] Full graphics stack: PBR, normal maps, volumetric clouds, shadow maps, global illumination, SSR, particles, bloom, rain
- [x] Divided wider highway with merges, flyovers, bridges and real turns
- [x] Indicators, police checkpoints, chai/snacks eating scene, garage with lift and mechanic
- [x] 4x4 mode, manual/automatic gearbox, fixed fuel consumption and pacing
- [x] Character select with five real garages and per-vehicle mileage/top speed
- [x] Functioning phone: calls, messages, camera gallery, route map, viewpoints
- [ ] Confirm final key bindings and update the Controls table
- [ ] Leg 2: into Nepal
- [ ] Further circumnavigation legs, each with its own buildings, culture, environment, weather and people
- [ ] Publish to GitHub and replace the placeholder links and badges

## Credits

- **Concept and direction:** Swayamdeep (DJ Orun) — the circumnavigation route, the Hilux, and every feature request that shaped the game
- **The garage gang:** Kuller (Srijan), Pondit (Soham), Middya (Aditya) and Mondal — characters, vehicles and reference photos
- **Built with:** Muse
