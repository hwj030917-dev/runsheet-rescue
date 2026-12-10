# Run Sheet Rescue

**A run sheet that survives the delay.** A single-file browser tool for live event operators (conferences, festivals, MICE events).

When an event runs three minutes late, the printed run sheet is already wrong. Operators re-plan the rest of the programme in their head, on paper, or in a group chat — while the venue clock keeps moving. Run Sheet Rescue takes the overrun as input and recomputes the whole sheet: what shifts, which fixed-time anchor (keynote, live stream, shuttle) is now at risk, and exactly how many minutes to cut from which flexible blocks to finish on time.

Live demo: https://hwj030917-dev.github.io/runsheet-rescue/

![Run sheet overview](docs/01-overview-3x2.png)

![A five-minute overrun: downstream times shift, the fixed closing time is flagged as a collision, and the recovery plan names the minutes to give back](docs/02-delay-3x2.png)

![Stage monitor](docs/03-monitor-3x2.png)

## What it does

- **Paste a programme, get a run sheet.** Lines like `09:40 개회식 10` or `10:00 기조강연 30 고정` are parsed into timed blocks with durations.
- **Record reality as it happens.** Press `시작` when a segment actually starts; the tool computes the delay instead of the operator counting it.
- **Fixed-time anchors.** Blocks marked `고정` must start at their booked time. Slack before an anchor absorbs the delay; if the delay exceeds that slack, the block is flagged as a collision.
- **Recovery suggestions.** The tool proposes which flexible blocks (breaks, movement, Q&A) to shorten and by how many minutes, so the programme still ends on time.
- **Print sheet and stage monitor.** A one-page printable run sheet, plus a full-screen monitor showing only the current and next segment for the person running the room.

## How it was built

- No framework, no build step, no backend, no third-party libraries: one `index.html` with vanilla JavaScript and inline CSS. It works offline, which matters in venues with unreliable Wi-Fi.
- Calculation core: the planned timeline is a cascade from the programme start; a fixed-time anchor forces its own start time and turns any surplus into waiting time. Live marks then replay the cascade from the last recorded segment, so downstream times are always derived, never stored.
- Recovery: remaining flexible minutes are collected from un-started blocks (capped per block), then allocated from the end of the programme backwards until the overrun is covered.

## What changed after the first test

The first version simply shifted every remaining block by the delay. Running a 16-segment conference programme through it exposed three things:

1. **Anchors broke.** A 5-minute overrun pushed the fixed 10:02 keynote, which cannot move. The reflow now absorbs delay into slack before an anchor and flags collisions instead of silently moving booked times.
2. **The operator was still counting minutes by hand.** Manual "+N minutes" entry became a single `시작` tap per segment: the delay is derived from the actual start time.
3. **"Speed up" is not a plan.** The tool now names the blocks that can give minutes back, in the order that costs the audience least.

## Status

Prototype built for Silicon Valley Buildathon (December 2026). Sample programme is a fictional conference; replace it with your own via `프로그램 편집`.

## License

MIT
