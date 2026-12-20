# Trenches

**A daily football run-game read challenge.** Pick your personnel, call a run, read the defensive front, audible if you need to, and watch the play unfold on a top-down field. Five snaps a day, scored on efficiency.

## How to play

1. **Read the situation.** Down, distance and field position decide which personnel groups you can send in and which fronts the defense will show.
2. **Pick personnel and call a run.** Choose from 10, 11, 12, 21, 22 or 23 personnel, then pick one of the run plays that grouping can run.
3. **Read the front.** The defense lines up in a front that may or may not stop your call. Count the box and compare it with your blockers.
4. **Audible or keep it.** Switch to any run in the same personnel before the play clock expires. If the clock runs out, you take a 5-yard delay of game.
5. **Watch it hit.** The run plays out with blockers, pullers, the handoff and pursuit. Then you see why it worked or failed, and which calls would have beaten that look.

## Modes

- **Daily five:** the same five situations for everyone each day. The same calls always produce the same result.
- **Unlimited:** endless random situations, unlocked after you finish the daily five. Tracks your efficiency and your best streak of successful runs.
- **Rookie / Pro:** Rookie names the front and counts the box, with a 20-second clock. Pro shows only the alignment and gives you 12 seconds.

## Scoring

A run counts as a **success** if it gains 40% of the yards needed on 1st down, 60% on 2nd, or all of them on 3rd or 4th.

| Event | Points |
|---|---|
| Successful run | +50 |
| First down | +20 |
| Touchdown | +40 |
| Yards gained | +2 per yard (max +40) |
| Yards lost | −3 per yard |
| Attacked the front's weakness | +15 |
| Fumble | −60 |
| Delay of game | −10 |

The five snaps add up to a letter grade from A+ to F.

## What's inside

- **18 run plays:** Inside Zone, Outside Zone, Duo, Power, Counter, Iso, Dive, Trap, Toss, Pin & Pull, Buck Sweep, Jet Sweep, Draw, Zone Read, Speed Option, QB Power, QB Sneak and Wham.
- **11 defensive fronts:** 4-3 Over, 4-3 Under, 3-4 Okie, Tite, 4-2-5 Nickel, 3-3-5 Stack, 46 Bear, Wide-9, 5-2 Eagle, Goal line 6-2 and Dime. Some fronts come with single-high or two-high safety looks.
- **A built-in film room** listing what each front stops and what it gives up.

## Running it

It's a single static file with no build step and no dependencies. Open `index.html` in a browser or host it anywhere that serves static files (GitHub Pages, Netlify, Cloudflare Pages).

Stats and daily progress are saved in each player's browser (`localStorage`). Nothing is sent to a server.
