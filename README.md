# Tire Tester

![Tire Tester](images/banner.png)

A tire with a face, a rev counter and a ramp. Pick your tire, set the pressure,
tip the ramp, rev him up and let go at the right moment — then see how far he
bounces, rolls and flies.

By **Jay Chugstein** (jaychugstein) · MIT License · Arduboy FX / FX-C (uses the FX flash chip).

## Get it

- **In your browser:** [play it now](https://jaychugstein.github.io/Tire-Tester/) (works on phones too)
- **On your Arduboy, the easy way:** [open this page and click once](https://jaychugstein.github.io/Arduboy-Collection/). It puts all 15 of my games on an FX or FX-C, this one included, and replaces what's on there now
- **Just this game, on an Arduboy FX-C** (USB-C socket): [download TireTester-FX-C.arduboy](https://github.com/jaychugstein/Tire-Tester/raw/main/release/TireTester-FX-C.arduboy)
- **Just this game, on an Arduboy FX** (micro USB socket): get TireTester.arduboy from [Releases](https://github.com/jaychugstein/Tire-Tester/releases/latest)
- To put a download on, open the [Arduboy Web Flasher](https://bateske.github.io/ArduboyWebFlasher/) in Chrome or Edge and pick the file
- **On your POOM:** [install it from this page](https://jaychugstein.github.io/POOM-Apps/#arduboy)
- **All 15 of my games together:** [The Jay Chugstein Collection](https://github.com/jaychugstein/Arduboy-Collection)

![](images/screenshot1.png) ![](images/screenshot2.png)

## Controls

| Button | What it does |
|---|---|
| Up / Down | Change the setting on each setup screen |
| A or B | Next screen · at the start line, hold to rev and let go to launch · after a run, go again |
| Right / Left | After a run: go again / back to the title |

A and B do exactly the same thing everywhere, so it doesn't matter how your device maps them.

## How a run works

1. **Sound** — on or off (remembered).
2. **Tire type** — five tires, each with its own tread and its own strengths.
3. **Tire pressure** — 15 to 45 PSI; watch the tire squash or round out.
4. **Ramp angle** — 15° to 60°.
5. **Start line** — hold A or B to rev. Let go when the needle is in the
   white notch in the red zone for a **PERFECT LAUNCH**. Too early is weak, too late
   still gets most of the speed.

That's 350 different setups (5 tires × 7 pressures × 10 ramp angles).

### Tires

| Tire | Good at | Bad at |
|---|---|---|
| Summer | Fastest start | Lowest bounce |
| Winter | Soft landings (keeps speed) | Slow start |
| All Season | Rolls the farthest | — all round |
| A/T | Bouncy | Shorter roll |
| M/T | Biggest bounce | Slowest start |

Low pressure grips better and lands softer but stops sooner; high pressure bounces
more and rolls farther but grips less. Low ramps keep your speed, steep ramps give
big air.

## What's out there

Everything on the course helps you:

**On the ground:** speed bumps, boost arrows, kicker ramps, trampolines, tire stacks
and pickup trucks.

**In the air:** hubcaps and birds (+100 each), boost rings and blimps to bounce on.

Your score is distance plus pickups plus a bonus for your launch. The best score is
saved.

## Install

Load `release/TireTester.arduboy` (FX) or `release/TireTester-FX-C.arduboy` (FX-C) with any FX-aware uploader (for example the
Arduboy Web Flasher or the Arduboy-Python-Utilities), or the `.hex` together
with `release/TireTester-fxdata.bin` (these loose files are for the FX).

The game is built with `ARDUBOY_NO_USB` to save space, like most cart games:
to upload something else afterwards, press reset when the uploader asks.

## Building from source

The sketch is in `TireTester/` and needs the **Arduboy2**, **ArduboyFX** and
**ArduboyTones** libraries. The game fills the Arduboy almost completely, so the
source sets a few size-saving compiler options itself (top of `TireTester.ino`).

* **Arduino IDE:** open `TireTester/TireTester.ino`, pick an Arduboy board,
  compile, then upload `TireTester/fxdata/fxdata.bin` as the FX data.
* **Command line:** `./build.sh` (edit the paths at the top) → `build/TireTester.hex`.

All the art is drawn by Python scripts in `art/` (needs numpy, scipy and Pillow)
and packed into the FX data:

```
cd art
python3 title_text.py && python3 sprites.py && python3 tread.py
python3 psi_types.py && python3 tach.py && python3 hero.py && python3 hero_big.py
python3 fxpack.py      # writes TireTester/fxdata/fxdata.bin and TireTester/fxdata.h
```

`title_text.py` uses the Inter Black Italic font (SIL Open Font License).

## Browser version

`docs/` is a small web page that runs the real game file in the
[Ardens](https://github.com/tiberiusbrown/Ardens) emulator (MIT, by Peter Brown).
It's served by GitHub Pages from the `docs` folder.

## Credits

Made by Jay Chugstein (jaychugstein). I didn't make the parts below. These people did, and I'm grateful to every one of them.

| What | Who | Licence |
| --- | --- | --- |
| [Arduboy2](https://github.com/MLXXXp/Arduboy2), including its small letters | Scott Allen, from the [Arduboy library](https://github.com/Arduboy/Arduboy) by Kevin Bates and others | BSD-3-Clause |
| [ArduboyFX](https://github.com/MrBlinky/ArduboyFX) | Mr.Blinky | CC0 |
| [ArduboyTones](https://github.com/MLXXXp/ArduboyTones) | Scott Allen | MIT |
| [Arduino AVR core](https://github.com/arduino/ArduinoCore-avr) | Arduino and its contributors | LGPL-2.1 |
| [Ardens](https://github.com/tiberiusbrown/Ardens), the emulator that runs the browser version | Peter Brown | [MIT](docs/ARDENS_LICENSE.txt) |
| [Inter](https://github.com/rsms/inter) lettering | Rasmus Andersson | SIL Open Font License |

The [Arduboy](https://www.arduboy.com) was created by Kevin Bates. This is a fan-made game. It isn't made, approved or supported by Arduboy.

## License

MIT. See [LICENSE](LICENSE).
