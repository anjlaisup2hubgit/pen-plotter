# How to Build Your Handwriting Pen Plotter (Arduino Uno version)

Nov 30, 2026

## Overview

You will build a small machine that sits beside your paper and reaches over it with a pen arm. It has no floor, so it works on loose sheets, notebooks, cards and envelopes. It can write anywhere inside an A4-sized area. One motor moves the pen left and right. A second motor moves the pen forward and back. A tiny third motor lifts the pen off the paper and puts it back down.

A small control board called an Arduino Uno tells the motors what to do. Your computer sends it a list of simple moves, such as "pen down, go to this spot, pen up". This list of moves is called G-code. The program you write later will turn your typed Google Doc into this list.

A board called a CNC Shield plugs straight on top of the Uno. It holds the motor drivers and has screw terminals for the motors and power, so there is very little loose wiring. The Uno runs free control software called GRBL. You will use a version of GRBL that can also drive the pen-lift servo.

The Uno has no WiFi. It stays connected to your computer by a USB cable while it writes.

Expect the build to take two or three weekends if you are new to this.

**How the parts connect:** Computer → USB → Arduino Uno → CNC Shield with two motor drivers → two motors that move the pen. The CNC Shield also passes one signal to a small servo motor that lifts the pen.

## Parts list

Many online stores sell the motion parts as a "3D printer spare parts" set, which is often cheaper. Check prices locally before you buy.

| Part | How many | What it does |
| --- | --- | --- |
| Arduino Uno R3 (or a good copy) | 1 | The brain; reads moves from your computer over USB |
| Arduino CNC Shield V3 | 1 | Plugs onto the Uno; holds the motor drivers and connects motors and power |
| A4988 motor driver | 2 (buy 3) | Small chips that give power to each motor |
| 12 V to 5 V step-down board, at least 1 A | 1 | Turns 12 V into 5 V for the servo |
| NEMA 17 stepper motor | 2 | Moves the pen left/right and forward/back in tiny exact steps |
| SG90 servo motor | 1 | Lifts the pen up and down |
| 12 V power supply, at least 2 A | 1 | Powers everything |
| GT2 timing belt, 6 mm wide | 2 m | Motors pull the pen holder with it |
| GT2 pulley, 20 teeth, 5 mm hole | 2 | Fits on each motor shaft to grab the belt |
| GT2 idler pulley, smooth | 3 (buy 4) | Turns the belt around |
| Smooth steel rod, 8 mm | 4 (two about 420 mm, two about 340 mm) | Tracks the pen holder slides on |
| LM8UU linear bearing | 8 | Lets parts slide smoothly on the rods |
| Wood or 3D printed end blocks with rubber feet | 2 | Hold the two bottom rods and stop the machine sliding |
| Wood blocks or 3D printed holders | several | Hold the rods, motors and pen |
| Jumper wires, mixed pack (male to female, male to male, female to female) | 1 pack | Connect the servo and the step-down board; male to female does most of the work |
| Jumper caps (small black or yellow clips) | 6 | Set the fine steps under each driver; most shields come with them |
| USB-A to USB-B cable (printer-style) | 1 | Loads the software and sends the writing from your computer |
| Screws, zip ties, small clamp for the pen | some | Holding things together |

**Tools:** screwdriver set, drill, small saw, ruler, hot glue gun, small Phillips screwdriver for the drivers, and a multimeter.

**Free 3D print files:** search for "XY pen plotter" on Printables or Thingiverse. Many designs fit these exact parts. A local print shop can print them if you do not own a printer.

## Build the crossed frame

This is the same crossed layout as the small ready-made kits, made bigger for A4. The machine sits on the table beside your paper. Its pen arm reaches out over the paper. It has no floor, so the paper can be any size, a notebook or a card.

```
Top view (back of the machine is at the top)

        [Y motor]
     +--------------+  <- end block with rubber feet
     |  |   |   |   |
     |  |   |   |   |          + - - - - - - - - - - - +
     |  |   |   |   |          |                       |
  +--+--+---+---+---+--+       |                       |
==|  |  [X motor]  |  |========|=====[ PEN HOLDER ]   |   <- X rods slide left-right
==|  |   center    |  |========|=====[  + servo   ]   |
  +--+---block-----+--+       |                       |
     |  |   |   |   |          |   any paper,          |
     |  |   |   |   |          |   notebook or card    |
     |  |   |   |   |          + - - - - - - - - - - - +
     |  Y   Y   Y   |
     | rod belt rod |
     +-----(o)------+  <- idler, end block with rubber feet
```

The **bottom rods** (Y) lie on the table and run front to back. A **center block** slides along them. The **top rods** (X) pass through the center block at a right angle and slide left and right. The pen holder sits on the end of the top rods, over the paper.

1. **Make two end blocks.** Cut two wood blocks, about 100 × 40 × 30 mm, or print them. Drill two 8 mm holes in each, 60 mm apart. Stick rubber feet underneath.
2. **Fix the bottom rods.** Push the two 420 mm rods into both end blocks. Measure that the rods are 60 mm apart at both ends. If they are not parallel, the center block will stick.
3. **Build the center block.** Use a wood block or a printed part, about 100 × 80 mm. Fix four bearings underneath, two on each bottom rod. Fix four more bearings on top, turned 90 degrees, for the top rods.
4. **Fit the top rods.** Slide the two 340 mm rods through the top bearings. Join their left ends with a small block. Join their right ends with the pen holder plate.
5. **Mount the Y motor.** Fix it on the back end block. Fix an idler on the front end block. Run the Y belt between them and clamp both ends to the center block.
6. **Mount the X motor.** Fix it on top of the center block. Clamp one end of the X belt to the left end block of the top rods. Run it under one idler, over the motor pulley, under a second idler, then clamp it to the pen holder. Fix both idlers on the center block, one on each side of the motor. This "omega" loop lets a motor that stays still pull rods that move.
7. **Set the pen height.** The pen tip should sit about 3 mm below the pen holder when down. It falls onto the paper by its own weight, so small changes in paper thickness do not matter.
8. **Check by hand.** With power off, slowly push the pen to every corner of an A4 area. Nothing should rub, catch or tilt.

**Writing on different paper:**

- **Loose sheets:** tape the corners down, or the pen will drag the sheet.
- **Notebooks:** clip the open page flat with binder clips. If the notebook is thicker than about 10 mm, raise the machine on a book of the same height.
- **Cards and envelopes:** tape them down and use a smaller page size in your handwriting program.
- **Rough or soft paper:** a felt-tip pen skips less than a gel pen.

**Tip:** the further the pen reaches out, the more the arm can bend and shake. Write a little slower if lines at the far edge look wobbly.

## Build the pen lift

The pen should fall onto the paper by its own weight. The servo only lifts it up. This gives an even, gentle pressure, which looks more like real handwriting.

1. Fix a short upright tube or slot to the pen holder plate. The pen must slide up and down in it freely, with no wobble.
2. Clamp a small collar or a zip tie around the pen, a little above the tube. This gives the servo something to push against.
3. Glue the servo beside the tube. Fit the plastic arm that comes with the servo.
4. Set the servo so its arm pushes up under the collar when turned one way. Turned the other way, the arm should move fully clear so the pen rests on the paper.
5. Adjust the height so the pen lifts about 3 to 5 mm off the paper. More lift than that wastes time on every letter.

**Pen choice:** a gel pen or fine felt-tip pen writes with almost no pressure. A ballpoint needs pressure, so it often skips on a light pen lift.

## Wire the electronics

```
 Computer --USB cable--> [ Arduino Uno ]
                               |
                     (shield plugs on top)
                               |
                  +---------------------------+
   12 V supply -->| 12V  CNC Shield V3         |
                  |  [X driver]  [Y driver]    |
                  |   4 pins      4 pins       |
                  |  end stops: Z+  signal GND |
                  +----|-----------|------|----+
                       |           |      |
              X motor  |  Y motor  |      +--------> servo brown
                       |           +---------------> servo orange
   12 V supply --> [12 V -> 5 V step-down] 5V -----> servo red
                                          GND -----> shield GND
```

Always unplug the 12 V power before you change any wire. Plugging or unplugging a motor while powered can burn out its driver chip.

**What the shield connects for you:** once the shield is on the Uno, the X and Y motor signals and the driver on/off signal are already joined. You only wire the motors, the 12 V power and the servo.

| Uno pin | Shield label | Goes to |
| --- | --- | --- |
| D2, D5 | X driver | X motor STEP and DIR (done by the shield) |
| D3, D6 | Y driver | Y motor STEP and DIR (done by the shield) |
| D8 | EN | Turns both drivers on (done by the shield) |
| D11 | Z+ end stop | Servo signal (orange wire) |
| GND | GND on the end stop header | Servo brown wire and step-down ground |

1. **Set the step-down board first.** Connect only the 12 V supply to its input. Turn its small screw until a multimeter on its output reads 5.0 V. A wrong voltage here can kill the servo.
2. **Fit the shield.** Line up the shield's pins with the Uno's sockets and press it down evenly. Every pin should go in; none should be bent or left outside.
3. **Set the fine steps.** Under each driver space are three pairs of pins marked M0, M1 and M2. Put a jumper cap on all three pairs for the X driver, and all three for the Y driver. This sets 1/16 steps, which makes lines come out smooth.
4. **Seat the drivers.** Push an A4988 into the X space and one into the Y space. Match the pin marked EN on the driver to the EN mark on the shield. A driver put in backwards will burn out at power-on.
5. **Connect the motors.** Plug each motor's four wires into the four pins beside its driver. If a motor later runs the wrong way, turn the plug around, or change the setting described in the next section.
6. **Connect the servo.** Orange goes to the Z+ end stop signal pin. Brown goes to the GND pin beside it. Red goes to the 5 V output of the step-down board. Join the step-down board's GND to the shield's GND too. Do not power the servo from the Uno's own 5 V pin; it can make the Uno restart.
7. **Connect 12 V.** Screw the 12 V supply into the shield's power terminal and into the step-down input. Red or + goes to +. Black or − goes to −. Check this twice. The shield will burn out if this is backwards.
8. **Set the motor strength.** Each A4988 has a tiny screw. It sets how much power the motor gets. With 12 V on, touch a multimeter between that screw and ground. Turn the screw until it reads about 0.6 V. Raise it a little later only if the motor skips. Lower it if the motors get too hot to touch.

The Uno itself gets its power from the USB cable. It does not need the step-down board.

## Load the control software and set it up

The Uno runs free control software called GRBL. Normal GRBL cannot drive a servo, so you will use **grbl-servo**, a version of GRBL changed to send a servo signal on pin D11 (the Z+ end stop on the shield). Pen down and pen up become two simple commands: `M3` and `M5`.

Unlike some other boards, GRBL has no setup file. You set up your machine by typing short `$` commands, and the Uno remembers them after power-off.

### Put grbl-servo on the Uno

1. Install the free [Arduino IDE](https://www.arduino.cc/en/software) on your computer.
2. Download [grbl-servo](https://github.com/robottini/grbl-servo) as a ZIP file (green **Code** button → **Download ZIP**).
3. In the Arduino IDE, choose **Sketch → Include Library → Add .ZIP Library** and pick the ZIP file. If you already have a library called "grbl", remove it first, or the IDE may use the wrong one.
4. Open **File → Examples → grbl → grblUpload**.
5. Plug the Uno into your computer by USB. Do not connect 12 V yet. Choose **Tools → Board → Arduino Uno** and pick the Uno's port under **Tools → Port**.
6. Click **Upload** and wait until it says "Done uploading". The example looks almost empty; that is normal, because all of GRBL is in the library.

### Connect to it

Use [Universal Gcode Sender](https://winder.github.io/ugs_website/) (UGS). Pick the Uno's port, set the speed to 115200, and click Connect. You should see a line starting with `Grbl`. Type commands in the box at the bottom of UGS.

### Enter your machine's settings

Type each of these lines and press Enter after each one:

```
$100=80
$101=80
$110=3000
$111=3000
$120=200
$121=200
$130=210
$131=297
$20=0
$21=0
$22=0
```

Type `$$` to see every setting and check your numbers were saved.

**If a motor runs the wrong way:** type `$3=1` to flip X, `$3=2` to flip Y, or `$3=3` to flip both.

### Why 80 steps per millimetre

The Uno counts motor steps, not millimetres. You must tell it how many steps move the pen 1 mm.

steps per mm = (200 × 16) ÷ (2 × 20) = 80

The motor takes 200 full steps per turn. Each full step is cut into 16 fine steps by the jumper caps. Each belt tooth is 2 mm apart. The pulley has 20 teeth, so one turn moves the belt 40 mm.

### What the other numbers mean

| Setting | Value | Meaning |
| --- | --- | --- |
| `$100`, `$101` | 80 | Steps per mm for X and Y |
| `$110`, `$111` | 3000 | Top speed for X and Y, in mm per minute |
| `$120`, `$121` | 200 | How fast the pen speeds up |
| `$130` | 210 | Largest left-right distance (A4 width) |
| `$131` | 297 | Largest front-back distance (A4 height) |
| `$20`, `$21`, `$22` | 0 | Turns off travel limits, end stop switches and homing; this machine has no switches |

### Sending G-code

Open your G-code file in UGS with **File → Open**, then press the play button. Keep the USB cable connected and the computer awake until the page is finished.

## First tests

Do these tests in order. Each one checks one part of the machine. Type each command in the command box in UGS.

1. **Pen lift.** With no pen in the holder, type `M3 S90` and press Enter. Then type `M5`. The servo arm should swing between two positions. Decide which one is pen down. If the swing is too small or too big, try other numbers after `S`, such as `M3 S50` or `M3 S120`, until the pen lifts 3 to 5 mm. Write down the number that works.
2. **Set the start point.** Push the pen holder by hand to the front-left corner of the paper. Type `G92 X0 Y0`. This tells the machine "you are at zero now". Do this every time you turn the machine on.
3. **Move test.** Type `G0 X50`. The pen holder should move 50 mm to the right. Type `G0 Y50`. It should move 50 mm away from you. If a motor goes the wrong way, see the note about `$3` above.
4. **Size check.** Measure the moves with a ruler. If 50 mm came out as 52 mm, the steps per mm is off. New value = 80 × 50 ÷ 52 = 76.9. Type `$100=76.9` for X, or `$101=76.9` for Y.
5. **Draw a square.** Put in a pen and tape down a sheet of paper. Send these lines one at a time. This example assumes `M3 S90` is pen down and `M5` is pen up:

```
G92 X0 Y0
M5
G0 X20 Y20
M3 S90
G4 P0.3
G1 X70 Y20 F2000
G1 X70 Y70
G1 X20 Y70
G1 X20 Y20
M5
G4 P0.3
G0 X0 Y0
```

`G4 P0.3` waits 0.3 seconds so the servo can finish moving before the pen travels. If `M5` is pen down on your machine, swap the `M3 S90` and `M5` lines. Use your own `S` number if you found a better one. A good result is a clean 50 mm square whose last corner meets the first. A gap at the corner usually means a loose belt or pulley screw.

## Common problems and fixes

| Problem | Likely cause | Fix |
| --- | --- | --- |
| Servo does not move at all | Normal GRBL was loaded instead of grbl-servo, or wrong pin | Upload grbl-servo again; check the orange wire is on the Z+ end stop signal pin |
| Servo moves too little or too much | The `S` number does not suit your servo | Try other `S` numbers with `M3` |
| Uno restarts when the servo moves | The servo pulls too much power | Power the servo from the 5 V step-down board, not the Uno |
| Motors do not move at all | No 12 V on the shield, or drivers in the wrong way | Check the 12 V terminal; check the EN pin on each driver matches the shield |
| Motor buzzes but does not turn | One motor wire pair is swapped, or power is too low | Check the wire order; turn the driver screw up a little |
| UGS cannot connect | Wrong port or speed, or the Arduino IDE still has the port open | Close the Arduino IDE; pick the right port and 115200 |
| Error about limits or alarm at start | End stop or homing settings are on | Type `$20=0`, `$21=0` and `$22=0`, then `$X` to unlock |
| Lines are wobbly | Belt is loose, rods are not parallel, or the pen arm reaches too far | Tighten the belt; re-measure the rods |
| Shapes come out slanted | The top rods are not square to the bottom rods | Adjust until all corners are 90 degrees |
| Motor or driver gets very hot | Driver power is set too high | Turn the driver screw down |
| Motor skips and shapes drift | Speed is too high or power too low | Lower `$110`, `$111`, `$120` and `$121`; or raise driver power a little |
| Ink skips | Pen needs pressure, or lift is too high | Use a gel or felt-tip pen; lower the pen tube slightly |

## Next step: connect it to your handwriting

Once the square draws cleanly, the machine is done. The next job is the program that writes your Google Doc in your handwriting.

- [ ] Write each letter, number and mark 2 or 3 times on a tablet, or on grid paper to trace later.
- [ ] Save each letter as a set of pen strokes.
- [ ] Download the Google Doc as plain text (**File → Download → Plain text**).
- [ ] Run the program to turn the text into G-code, with small random changes so no two letters look the same. Pen down and pen up are `M3 S90` and `M5` (use your own `S` number), each followed by a short `G4 P0.3` pause.
- [ ] Open the G-code file in UGS and press play.

## Sources

- [GRBL on GitHub](https://github.com/gnea/grbl)
- [grbl-servo on GitHub](https://github.com/robottini/grbl-servo)
- [GRBL settings explained](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration)
- [Universal Gcode Sender](https://winder.github.io/ugs_website/)
- [Arduino IDE](https://www.arduino.cc/en/software)
