# Drawbacks of the DIY Pen Plotter, and How It Compares to Store-Bought Ones

Dec 15, 2026

This note looks at the machine in `handwriting-pen-plotter-guide.md` and asks two questions:

1. What are its weak points?
2. How much worse (or better) is it than a plotter you can buy?

**Short answer:** if you build it carefully, it can write neat handwriting that most people would accept as real. It will be slower, a bit shakier at the far edge of the page and a lot more work to set up than a store-bought plotter. The biggest gap is not the drawing itself. It is the time you spend building, tuning and writing your own software.

Prices and specs below are rough. Store prices change often, so check them before you decide.

## Drawbacks

### 1. The pen arm sticks out (biggest weakness)

The pen sits on the end of two rods that reach out over the paper, held only at the center block. This is called a cantilever: a beam held at one end only.

- The further the pen reaches, the more the arm bends and shakes.
- Lines at the far edge of the page can look wavy or slightly doubled.
- Fast direction changes (sharp corners in letters) make the arm wiggle.

Store-bought plotters use the same idea, but with stiff metal rails, tight factory fits and tuned speeds, so the shake is much smaller.

**What it means for you:** write slower near the far edge, and keep the pen holder as light as you can.

### 2. Hand-made frame parts

The end blocks and center block are cut and drilled by hand (or printed).

- Holes that are not exactly 60 mm apart, or not straight, make the bearings rub or stick.
- If the top rods are not at exactly 90 degrees to the bottom rods, every square comes out slanted.
- Wood can swell or shrink with damp weather and slowly go out of line.

A factory machine is square and straight out of the box. Yours will need checking and adjusting.

### 3. Thin 8 mm rods

8 mm steel rods bend a little under their own weight and the weight of the motor and pen holder. Over 340 to 420 mm this is enough to notice. Store-bought plotters often use aluminium rails, which are stiffer for their weight.

### 4. The Y motor carries the X motor

The X motor sits on the center block, so the Y motor has to push the X motor, the top rods and the pen holder around. More weight means:

- slower speed-up and slow-down,
- more shake when stopping,
- more chance of the motor skipping a step.

### 5. No "home" switches

The machine has no switches to find its starting corner, so:

- you push the pen to the corner by hand and type `G92 X0 Y0` every time you turn it on,
- the start point moves a little every time, so text will not line up exactly between pages,
- if a motor skips a step mid-page, the machine does not know, and everything after that is shifted.

Many store-bought plotters also skip home switches, but they are tuned so skipping almost never happens.

### 6. Cheap, noisy pen lift

The SG90 servo is the cheapest servo there is.

- It can twitch or buzz while holding still.
- Its plastic gears wear out.
- The pen may not land in exactly the same way every time.

Store-bought plotters use better pen lifts with a gentler, more even drop.

### 7. Loud and warm motor drivers

A4988 drivers make the motors whine and hum, and they get hot. Newer "silent" drivers (often sold as TMC2208 or TMC2209) are much quieter and fit the same shield. Store-bought plotters are usually quieter.

### 8. Old, hobby control software

GRBL on the Uno works well, but:

- grbl-servo is a small hobby version made by one person, not a big supported project,
- the Uno has very little memory, so there is no room for new features,
- the computer must stay plugged in and awake for the whole page.

### 9. You must write the handwriting software yourself

This is the biggest difference in practice. Store-bought plotters come with ready-made software (for example add-ons for the free drawing app Inkscape) that can already draw text in single-line fonts. With this build you still have to:

- record each letter of your handwriting,
- write a program that turns text into G-code,
- add small random changes so letters do not look copied.

### 10. Time and skill

- Build time: about 2 or 3 weekends if you are new.
- Tuning time: often another weekend of fixing belts, rods and settings.
- Many small things can go wrong (driver in backwards, wrong voltage, power wires swapped), and some of them burn out parts.

### 11. Smaller things

- Loose paper must be taped down, or the pen drags it.
- Thick notebooks need the whole machine raised.
- The 12 V wiring is safe if done right, but a wrong connection can kill the shield.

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
