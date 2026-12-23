# Market Forces: Living Economy

**A living world economy for Farming Simulator 25.**
Author: Josh | Version 2.0.0.1 | Singleplayer only | PC/Mac | English

Prices no longer follow the same seasonal curve every year. A simulated world economy runs behind your farm: it booms, slides into recessions, and reacts to droughts, trade bans and energy crises. Every product has its own market, and what happens in one market reaches the others.

## What it does

- **Every selling price moves**, including products added by mods and maps. Scarcity pushes prices up, oversupply pushes them down.
- **Buyers are individual.** Each selling point has its own stock, budget and specialties. Sell a lot in one place and its price drops, then recovers over a few weeks.
- **247 world events** with early warnings (some are false alarms), chain reactions and lasting effects.
- **Economic phases**: booms, recessions, inflation crises, supply chain crises, commodity supercycles. There is no fixed cycle to memorise.
- **Livestock markets** by species and age group.
- **Your costs move too**: seed, fertilizer, fuel, new and used machinery, repairs, leasing and land.
- **Pop-ups** when prices jump or fall, an event starts or the economy changes phase, each explaining what it means.
- **No rerolls.** The economy is saved with your savegame. Reloading continues exactly where it was.

## The Market Intelligence page (ESC menu)

- Commodity and livestock exchange with the best buyer for each product
- Charts from 24 hours to all time, with a forecast range
- Your Stock: what is in your silos, what it is worth now, and a hold/sell hint
- Your Sales: the price you got compared with the best buyer at that moment
- News archive, favorites, price alerts and all settings
- Favourites ticker: star a product to see its price at the top of the screen while you play

Rest the mouse on a column header for half a second to see what it means.

## Requirements

- Farming Simulator 25 on PC or Mac. Made and tested on game version 1.26.
- No other mods needed.
- **Singleplayer only.** It does not work in multiplayer or on servers.

## Install

1. Close the game.
2. Put `FS25_DynamicPrices.zip` in `Documents/My Games/FarmingSimulator2025/mods`. Do not unzip or rename it.
3. Start the game and turn the mod on for your savegame.

It works with new and existing savegames. As with any mod, back up your savegame first.

**To remove it:** turn it off or delete the zip. Prices go back to the game's normal ones. You can also delete `dynamicPrices.xml` from your savegame folder.

## Settings

Open ESC > Market Intelligence > Settings. Presets go from gentle to brutal: Vanilla Plus, Realistic, **Living Economy** (default), Dynamic, Hardcore and Economic Chaos, or make your own.

- Too many pop-ups? Raise the price threshold, show only your favorites, or turn them off.
- Too wild? Try Vanilla Plus or Realistic.
- You can switch off single parts, such as land, machinery or repair prices.

All settings are explained in `docs/CONFIG_GUIDE.md` inside the zip.

## Compatibility

- **Do not combine it with other mods that change selling prices**, for example Dynamic Market, Market Dynamics, Volatile Economy or seasonal price mods. The effects can stack or cancel out.
- **Realistic Livestock RM** 1.4.3.0 works. Animal values follow the livestock market.
- **Precision Farming:** its bonuses are paid separately and are not counted on the Your Sales page.
- **AI Cost** and **Advanced Damage System** also change prices. They run alongside this mod, but the effects multiply.
- Loan interest, contract rewards, building prices and production running costs are not changed.

## Known limits

- The mod's text is in English.
- Your Stock counts silos and silo extensions only, not pallets, bales, productions or animal pens.
- Charts and "change" columns fill up as you play. Until there is enough history, they show the change so far, marked `*`.

More details are in `docs/LIMITATIONS.md` inside the zip.

## Reporting a problem

Tell me what happened, your map and which other price or economy mods you use, and attach `log.txt` from `Documents/My Games/FarmingSimulator2025`. Copy the log before you start the game again, because it is overwritten each time.

## Credits

- Idea, design and in-game testing: Josh
- Code written and reviewed with AI tools: Anthropic Claude and OpenAI Codex
