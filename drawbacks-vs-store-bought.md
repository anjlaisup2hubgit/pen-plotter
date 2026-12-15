# Drawbacks of the DIY Pen Plotter, and How It Compares to Store-Bought Ones

Dec 15, 2026

This note looks at the machine in `handwriting-pen-plotter-guide.md` and asks two questions:

1. What are its weak points?
2. How much worse (or better) is it than a plotter you can buy?

**Short answer:** if you build it carefully, it can write neat handwriting that most people would accept as real. It will be slower, a bit shakier at the far edge of the page and a lot more work to set up than a store-bought plotter. The biggest gap is not the drawing itself. It is the time you spend building, tuning and writing your own software.

Prices and specs below are rough. Store prices change often, so check them before you decide.

## Drawbacks

1. **The pen arm sticks out:** the pen hangs on the end of rods held only at the center block, so it shakes and makes wavy lines, worst at the far edge of the page.
2. **Hand-made frame parts:** holes drilled by hand are rarely perfectly straight or evenly spaced, so bearings can stick and squares can come out slanted.
3. **Thin 8 mm rods:** the rods bend a little under the weight of the motor and pen holder, which store-bought aluminium rails mostly avoid.
4. **The Y motor carries the X motor:** the extra weight makes the machine slower to start and stop, shakier, and more likely to skip steps.
5. **No "home" switches:** you set the start corner by hand each time, so pages don't line up exactly, and a skipped step shifts everything after it without warning.
6. **Cheap pen lift:** the SG90 servo can twitch, buzz and wear out its plastic gears, so the pen doesn't always land the same way.
7. **Loud, warm motor drivers:** A4988 drivers make the motors whine and get hot, while quieter "silent" drivers (TMC2208 or TMC2209) fit the same board.
8. **Old hobby control software:** grbl-servo is a small one-person project on a low-memory board, and your computer must stay plugged in and awake for the whole page.
9. **You write the handwriting software yourself:** store-bought plotters come with ready text-drawing software, but here you must record your letters and write the program that turns text into moves.
10. **Time and skill:** expect 2 to 4 weekends of building and tuning, and some wiring mistakes can burn out parts.
11. **Paper handling:** loose paper must be taped down, and thick notebooks need the whole machine raised to match.

## How big is the difference?

### Types of plotters

| Type | Rough price | What you get |
| --- | --- | --- |
| **This DIY build** | about $80–$150 in parts, plus tools | Full control, cheapest, most work |
| **Cheap kit plotter** (sold under many brand names online) | about $100–$250 | Pre-cut parts, often the same Uno + GRBL electronics, quality varies a lot |
| **Mid-range ready-made plotter** (for example iDraw or UUNA TEK) | about $250–$500 | Metal frame, works out of the box, decent software |
| **Top hobby plotter** (AxiDraw by Evil Mad Scientist) | about $500–$900 | Very well made, quiet, great software and support |

### Side-by-side

These are rough, typical numbers, not lab tests. Your build may be better or worse depending on how carefully you make it.

| | This DIY build | Cheap kit | Mid-range | AxiDraw |
| --- | --- | --- | --- | --- |
| Writing area | A4 | A4 or A3 | A4 or A3 | A4, A3 or bigger |
| Repeat accuracy (how close it lands on the same spot twice) | about 0.2–0.5 mm | about 0.2–0.4 mm | about 0.1–0.2 mm | about 0.1 mm |
| Good writing speed | about 20–40 mm per second | about 30–60 | about 50–100 | about 50–150+ |
| Shake at far edge | noticeable | some | small | very small |
| Noise | loud whine | loud to medium | medium to quiet | quiet |
| Set-up time | 2–4 weekends | 1–2 evenings | under an hour | under an hour |
| Handwriting software | write your own | usually none | basic | good, with add-ons |
| Repairs | easy and cheap; you know every part | easy | spare parts from the maker | spare parts and good support |

### What these numbers mean for handwriting

Handwritten letters are usually 3 to 6 mm tall.

- **0.1 mm error** (AxiDraw): invisible.
- **0.2–0.3 mm error** (a well-built DIY or kit): mostly invisible; small letters like "e" and "a" may look a little rough if you look closely.
- **0.5 mm or more** (a loose or crooked DIY build): easy to see; letters wobble and loops do not close.

Real handwriting is a bit messy anyway, so small errors are much less of a problem for handwriting than for drawing neat shapes or maps.

### Time per page

A full A4 page of handwriting is roughly 15 to 30 metres of pen lines plus many pen lifts.

- This DIY build: often around **20–40 minutes** per page.
- A store-bought plotter: often around **8–20 minutes** per page.

So expect roughly **2 times slower**, mostly because the wobbly arm forces lower speeds.

## Overall

| Question | Answer |
| --- | --- |
| Will the writing look real? | Yes, if the frame is square and the belts are tight. |
| Will it look as clean as an AxiDraw? | Close but not quite: a bit rougher at small sizes and at the far edge. |
| Will it be as fast? | No, about half the speed. |
| Is it cheaper? | Yes, roughly a fifth to a half of the price of a ready-made one. |
| Is it less work? | No, much more: building, tuning and writing your own software. |

**Rule of thumb:** this build gives you maybe 70–85% of the result of a good store-bought plotter for a fraction of the price, but it costs you many hours. If what you mainly want is your handwriting on paper soon, a mid-range ready-made plotter plus your own handwriting program is the quicker path. If you enjoy building and learning how it works, the DIY build is worth it.

## Cheap upgrades that close the gap

| Upgrade | Rough cost | Fixes |
| --- | --- | --- |
| Silent drivers (TMC2208 or TMC2209) instead of A4988 | $10–$20 | Noise and heat |
| Metal-gear servo (for example MG90S) instead of SG90 | $5 | Twitchy, worn pen lift |
| 3D-printed frame parts from a tested design, instead of hand-cut wood | $10–$40 at a print shop | Crooked holes, slanted shapes |
| Thicker 10 mm rods, or aluminium rails, for the top arm | $15–$40 | Shake at the far edge |
| Two end-stop switches and turning homing on | $5 | Start point moving between pages |
