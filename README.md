# caravan
caravan_v1
CARAVAN (by RAJ PATEL)

A trade simulation set in the Checkerboard Jurisdiction of northwest New Mexico. You inherit a wagon, 30 water, and 100 silver. The rest is up to you.

## What It Is

Single-file browser game. No dependencies, no build step, no server. Open `index.html` and play.

Canvas map with DOM-based UI. Procedural wind audio. localStorage saves. Runs on desktop and mobile.

## How It Works

You move a caravan between 12 settlements across Navajo, Pueblo, Federal, and Checkerboard territory. Each settlement has its own economy — supply, demand, prices that shift based on trade volume and NPC activity. Routes have terrain types, water costs, faction patrols, and danger levels.

**Core loop:** Buy low, travel, sell high, manage water and wagon condition, build faction reputation, take contracts, survive events.

**What makes it interesting:**

- An illicit economy (peyote smuggling) that runs parallel to legal trade, with its own risk/reward curve, contact networks, and enforcement consequences
- Three faction reputation tracks that gate access to markets, contracts, and safe passage
- A global economy state machine that reacts to aggregate player behavior — too much smuggling triggers federal crackdowns, too little triggers pacification
- Route posture system (Lay Low / Steady / Push Hard) that trades speed against water, danger, and detection
- Weather, spoilage, breakdowns, and trail events that compound into genuine pressure
- A stranded system that gives you choices when the wagon fails instead of instant game over

## Opening Choice

At the start you pick one of two paths:

- **Nomad Run** — Haul peyote to Albuquerque. High payout. Marks you as a smuggler permanently. Federal settlements will tax and inspect you for the rest of the game.
- **Guild Contract** — Haul wool to Grants. Lower payout. Clean record. Pueblo faction head start.

Both are viable. The smuggler path generates more silver but locks you out of Federal contracts and caps your Fed reputation.

## Win Condition

Reach Albuquerque with 3000+ silver and TRUSTED status with at least 2 of 3 factions.

## Controls

- **Tap/click** settlements on the map to preview routes or open the market
- **Visit Town** opens the market at your current location
- **Intel** button in the top bar shows rumors, price history, route heat, and global economy state
- **Posture buttons** appear during travel (Lay Low / Steady / Push Hard)
- **Escape** closes modals

## Tech

- Vanilla HTML/CSS/JS, single file (~3000 lines)
- Canvas rendering for map, sky cycle, dust particles, wagon token
- DOM modals for all UI (market, events, intel, route preview)
- Web Audio API for procedural wind that reacts to weather
- localStorage for save/load with throttled auto-save

## Created By

Raj Patel (@rp.heic)
