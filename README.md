# Sentinel Formicarium

A living 3D ant farm in the browser, built with three.js (WebGPU, with automatic WebGL 2 fallback). Every grain of sand is simulated. Ants dig the nest one pellet at a time, raise brood from egg to adult, forage, and grow the colony over simulated weeks.

**Live:** https://jameskeithharwood.com/sentinel-formicarium/

## What's simulated

- **Soil:** layered strata (loam, sand, clay, silty sand, gravel) with embedded rocks the ants must tunnel around. Clay is slower to dig. Spoil pellets keep the colour of the layer they came from and form a mound that slides at its angle of repose.
- **Nest architecture:** vertical shafts with flat chambers attached, larger near the surface. Branch tunnels, chamber lobes and a second entrance appear as the colony grows. Excavated area tracks worker count, as in real nest casts.
- **Castes:** queen, workers, *Messor* majors (size set by larval diet), and winged gynes and males that leave on a nuptial flight.
- **Division of labour:** age polyethism (nurse, then digger, then forager) combined with a response-threshold model with reinforcement, so ants that do a job grow more likely to keep doing it.
- **Brood:** eggs, larvae (fed protein) and pupae, sorted into piles by stage. *Lasius* pupae spin cocoons; harvester pupae stay naked and darken as they mature. New workers hatch pale (callow) and darken over several days.
- **Behaviour:** pheromone trail recruitment, antennation, trophallaxis (mouth-to-mouth food sharing), carrying the dead to a refuse pile, seed milling into "ant bread", and resting reserves.
- **Species:** *Lasius niger*, *Tetramorium immigrans* (pavement ant), *Messor barbarus*, *Pogonomyrmex occidentalis*.

## Rival colonies (v2)

Put two colonies in one farm, any pairing of the four species. Each digs its own nest within its territory; the open ground between them is contested.

- **Recognition:** ants of different colonies grapple on contact, as real ants do when they smell foreign cuticular hydrocarbons. Pavement ants fight in long, mostly ritual tussles.
- **Alarm pheromone:** fights mark the sand (red in pheromone view) and recruit nearby workers as defenders. Defenders on home ground fight harder.
- **Raids:** a clearly stronger colony may send raiders into its rival's nest to carry off pupae. Stolen pupae hatch as loyal workers for their captors, as with slave-making *Formica*. Their biographies record where they came from.
- **Recovery:** a queen left without workers raises brood from her own reserves, as a founding queen does.
- **Cast by colony:** the nest cast can be tinted by which colony dug each tunnel.

## Seasons, weather and sound (v3)

- **Calendar:** a 96-day year of four seasons with a full day and night cycle. Sunlight swings across the farm, dusk turns warm, and night falls under moonlight and a warm observation lamp.
- **Temperature:** surface temperature follows the season and the hour, and deep soil stays buffered. Cold ants slow down, and brood develops faster in warm soil.
- **Winter hibernation:** workers cluster in the deepest chambers with the queen and the brood. Egg laying stops, larvae overwinter, and the colony wakes in spring.
- **Rain and soil moisture:** water soaks down through the soil as a visible dark wetting front, faster in sand and slower in clay. Damp soil is easier to dig, and colonies dig more after rain.
- **Floods and brood rescue:** heavy storms run off into the entrances and fill the lowest tunnels first. Nurses carry brood up to the highest dry chamber; brood left in floodwater can drown.
- **Snow:** snow cover builds on the surface in winter, insulates the soil and melts into it in spring.
- **Nuptial flights:** these happen only on warm summer afternoons after rain.
- **Soundtrack:** an original documentary-style score composed live with the Web Audio API. String pads, bass and celesta change key and pace with the season, the time of day and the weather. Optional nature sounds add birds, crickets, rain, wind and thunder that follows each lightning flash. Both are off by default and toggle in the notebook (**M** for music).

## Distinctive features

- **Nest cast:** pour virtual aluminium into the tunnels, after Walter Tschinkel's casting method, and lift the sand away.
- **Excavation chronology:** every grain records the day it was dug. The cast is tinted from gold (oldest) to blue (newest), and a replay slider re-grows the nest from day 0.
- **Ant biographies:** tap any ant to read its life story: hatch day, sequence of jobs, pellets hauled, food delivered, brood moved and distance walked.

The farm saves in your browser's local storage and resumes when you return. Press **N** to toggle the notebook and **H** to hide all menus.

## Versions

- **v3 (current):** seasons, day and night, weather, floods and snow, generative soundtrack. Saved colonies from v1 and v2 carry over.
- **v2 (archived):** rival colonies, pavement ants, menu controls. Still playable at [`/v2/`](https://jameskeithharwood.com/sentinel-formicarium/v2/).
- **v1 (archived):** the original single-colony farm, still playable at [`/v1/`](https://jameskeithharwood.com/sentinel-formicarium/v1/).

## Tech

One self-contained `index.html`. It uses three.js r187 from jsdelivr via an import map, `WebGPURenderer`, instanced articulated ants with procedural tripod gait and leg IK, a displaced soil mesh with procedural grain textures, PCF shadows, and a TSL depth-of-field pass for macro focus.

Built by James Keith Harwood II with Claude.
