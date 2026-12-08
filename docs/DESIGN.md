# citysim3000 design doc

Source: https://claude.ai/artifact/T52iT8hYLtdoKfYWN7Nb4b (copied 2026-12-08)

## Vision

A retro isometric city builder where you grow a town from 1800 to the present day, across a region of linked cities, while disasters and real-world pressures push back. It is built on a fork of [Cytopia](https://github.com/CytopiaTeam/Cytopia) and is for Adam and a few friends, not for sale.

- **Working title:** citysim3000 (Cytopia's name and logo stay upstream; ours gets its own)
- **Look:** Cytopia's pixel-art style, extended with period buildings for each era
- **Platforms:** Mac and Windows desktop

## Core loop

Zone land, connect it, supply it, tax it, and react as the city grows or stalls. Cytopia already has terrain, rendering, UI and zoning tiles; the simulation behind them is the main thing to build.

1. **Zone** residential, commercial and industrial land at light, medium and dense levels.
2. **Connect** with transport for the era: paths and roads, then canals, rail, trams, highways.
3. **Supply** power, water and later services (police, fire, health, schools).
4. **Fund** through taxes, loans and ordinances; spending sets service coverage.
5. **Grow:** demand for each zone type rises or falls with jobs, land value, pollution, crime and traffic.
6. **Repeat** at a bigger scale, with each era unlocking new tools and new problems.

## Eras from 1800

Games start in 1800 by default, and players can pick a later start. Each era unlocks tools by year, not by population, so history moves at a steady pace.

| Era | Years | Unlocks | New pressures |
| --- | --- | --- | --- |
| Early industrial | 1800–1850 | Dirt roads, canals, mills, wells, coal | Fire, disease, flooding |
| Railway age | 1850–1900 | Rail, gas lighting, sewers, steel bridges | Slums, industrial smog |
| Electric city | 1900–1945 | Power grid, trams, cars, telephones | Traffic, war shortages |
| Post-war boom | 1945–1980 | Highways, suburbs, airports, nuclear power | Sprawl, oil shocks |
| Information age | 1980–2010 | Fibre, metro, recycling, office parks | Deindustrialisation, housing costs |
| Present day | 2010– | Solar, wind, EVs, flood defences, data centres | Climate, energy crises, trade disputes |

## Regions

A region is a grid of city plots (for example 3×3) on one shared terrain map. You play one city at a time; the others keep their last state and trade with it.

- **Edges connect:** roads, rail, power lines and water pipes that reach a plot's edge link to the neighbour.
- **Trade:** buy or sell power, water and waste capacity; commuters cross borders and fill jobs.
- **Shared effects:** pollution, river flooding and disasters can spread across borders.
- **Region view:** a zoomed-out map showing every city's population, budget and links.
- **Friends (later):** a region file can be shared so each friend runs one city, taking turns.

## Disasters and modern events

Disasters strike at random, weighted by era, terrain and how well the city is prepared. Events are slower pressures that change the economy for months or years. Both can be turned off or tuned in settings.

**Disasters**

| Disaster | Eras | Triggered or made worse by |
| --- | --- | --- |
| Fire | All | Wooden buildings, no fire cover |
| Flood | All | Rivers, coast, rising sea level later |
| Epidemic | All | No sewers or hospitals, density |
| Earthquake | All | Region setting |
| Industrial accident | 1850+ | Heavy industry, chemical plants |
| Heatwave and drought | 1980+, rising | Climate score, water supply |
| Storm surge | 2010+ | Coast, missing flood defences |

**Modern events** (fictional, or loosely mirroring real trends; never real named leaders)

- **Climate:** a region climate score rises with emissions and raises flood, heat and drought odds.
- **Energy crisis:** fuel prices spike; cities on renewables or with power trade suffer less.
- **Trade dispute:** export demand for industry drops; commercial and tech zones less so.
- **Migration wave:** housing demand jumps; services strain.
- **Pandemic:** offices empty, commerce dips, health spending matters.
- **Tech boom:** high-tech industry demand surges for a few years.

## Tech base and milestones

The fork stays C++ with SDL2 and Cytopia's JSON tile data, built by CMake and Conan, with Windows and Mac builds from GitHub Actions (.github/workflows/build-game.yml). It stays GPL-3, so friends get the source with the game.

1. **Foundations:** Mac and Windows builds green (done), private repo, this doc agreed.
2. **Core sim:** zoning demand, roads, power, water, budget and growth playable in one city.
3. **Your features:** eras from 1800, regions, disasters, modern events.
4. **Polish and share:** period art, sound, save and load, balancing, installers.

## Background play and autopilot

The city keeps ticking when the game window isn't focused, and can run unattended. Autopilot plays safe, never takes big decisions, and logs everything it did.

- **Background mode:** the sim keeps running when minimised, at a chosen speed; a tray or menu bar icon shows population and funds.
- **Autopilot:** keeps the budget balanced, repairs damage, fights fires and floods, and extends existing roads, power and water to zoned land. It never demolishes, takes loans or rezones.
- **Limits:** a spending cap, and auto-pause on bankruptcy risk or a major disaster.
- **Catch-up report:** when you return, a summary of what happened (growth, events, money spent).
- **Shared regions:** a neighbour's city can run on autopilot while its owner is away.

## Decisions

- **Working title:** citysim3000. It's close to the SimCity 3000 name, so pick a distinct name before sharing it beyond the group.
- **Pace:** similar to classic city builders, roughly a game month every few seconds at normal speed, with pause and three speeds.
- **Regions:** 3×3 to start, with the data model sized for larger regions and for linking separate worlds over a network.
- **Events:** a mix of fictional events and ones that loosely mirror real-world trends, without naming real leaders.
- **Friends:** shared play in a common region is a future goal; the save format will allow it from day one.
