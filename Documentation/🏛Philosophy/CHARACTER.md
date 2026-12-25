# Character — AUDIO.PROCESS.BussCompressor

## What it cares about
It cares that the effect exists once. The page here tells the truth about where the effect runs.

## Its voice
The page speaks plainly:

> A launcher pointer. This entry has no interface or engine of its own.
> — `index.html:31`

The engine that it points at (in AUDIO.Sampler) speaks like this. Each line is one line of a longer comment.

> Switching the compressor OUT (the IN button) makes it a wire, sample for
> — `AUDIO.Sampler/libControl/Effects/BussCompressor/oaBussComp.js:326`

> So this ROUTES AROUND the engine rather than asking it to pass audio through:
> — `AUDIO.Sampler/libControl/Effects/BussCompressor/oaBussComp.js:333`

Each engine file also says that its looks are a homage to classic hardware, with no affiliation or endorsement.

## Odd choices
- `MIX` and `PARALLEL` are marked deprecated. They stay in the schema so that an old saved unit still loads. See `AUDIO.Sampler/libControl/Effects/BussCompressor/oaBussComp.js:212`.
- The page says the window is `Master Buss Comp`. The desktop display is named `Buss Compressor`.
- A notice page still describes its inputs and outputs, so `F1` answers even here.

## Scars
- Copies of the engine once sat in `src/`. They were removed, because a copy that nothing loads drifts and reads as live to a search.
- The desktop tile once opened this stub page, which loads no audio code. The tile then showed no application (PLAN-3315.01, `PODS/POD.THIN/OS/Launch Pad/app-database/build-app-database.js`).
