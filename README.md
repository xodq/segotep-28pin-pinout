# Segotep 750W modular PSU: 28-pin motherboard port mapped to standard ATX 24-pin

Lost the Segotep 28→24 cable? This is a pinout measured with a multimeter on a Segotep 750W fully modular PSU, plus notes on using a **standard 24-pin cable** in that port.

> ⚠️ This was measured on **one unit**. Segotep has used different pinouts across models. **Meter your own PSU before you plug anything into a motherboard.** Modular cable pinouts are not standardized, and the wrong cable can kill hardware.

![Segotep 28-pin over ATX 24-pin](segotep-28-vs-atx24.svg)

## The 28-pin port (PSU socket face)

Looking straight into the **PSU's socket**, with the **latch tab DOWN**. Columns 1–14 go left to right.

| Col | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Top**    | 12V* | 3.3V* | 3.3V | 3.3V | GND | 5V | GND | 5V | GND | PWR_OK | 5VSB | 12V | 12V | 3.3V |
| **Bottom** | empty | 5V* | 3.3V | -12V | GND | PS_ON | GND | GND | GND | GND | 5V | 5V | 5V | GND |

\* Columns 1–2 are extra pins not found on a 24-pin. They are most likely remote-sense lines (12V, 3.3V, 5V).

## TL;DR: a standard 24-pin cable works if you right-align it

Columns **3–14** line up with ATX 24-pin pins 1–12 (top) and 13–24 (bottom) exactly. The only difference is ATX pin 20 (NC, unused) lands on a GND, which is harmless.

So a **female-to-female 24-pin cable** (or a modified standard 24-pin cable), plugged into the **right 24 positions** of the 28-pin port, works. You may need to trim the plastic latch, because the tab sits in the middle of the 28-pin port. Zip tie it so it can't wiggle loose.

Our build (ASRock B450M Pro4) booted with this setup.

**Optional:** to feed the sense lines, jumper col 1 top to a 12V wire, col 2 top to a 3.3V wire, and col 2 bottom to a 5V wire. The real Segotep cable most likely merges them like this. Ours booted without them.

### ATX 24-pin reference (latch side facing down, pins 1–12 top, 13–24 bottom)

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1 | 3.3V | 13 | 3.3V |
| 2 | 3.3V | 14 | -12V |
| 3 | GND | 15 | GND |
| 4 | 5V | 16 | PS_ON (green) |
| 5 | GND | 17 | GND |
| 6 | 5V | 18 | GND |
| 7 | GND | 19 | GND |
| 8 | PWR_OK | 20 | NC |
| 9 | 5VSB | 21 | 5V |
| 10 | 12V | 22 | 5V |
| 11 | 12V | 23 | 5V |
| 12 | 3.3V | 24 | GND |

## How it was measured

1. **PSU unplugged**: continuity test from every pin to a known GND. That gave 9 grounds, matching the 9 grounds you'd expect for a 24-pin plus extras.
2. **PSU plugged in, off**: probe for standby. 5VSB measured ~5.1V, and PS_ON idled at ~3.3V.
3. **Jumper PS_ON to GND** (with a paperclip or wire) to start the PSU with no load. Measure every pin against GND to find 12V, 5V, 3.3V and -12V.
4. **PWR_OK** reads ~5V when running. It shows a slowly creeping resistance when off.
5. Count rails against the 24-pin expected totals.

## Gotchas that cost us hours

- **Plug face vs socket face are mirrored.** A pinout drawn looking into the PSU socket is flipped left-right from the cable's plug. Always say which face you mean.
- **Third-party "universal" modular cables (Amazon, etc.) are usually built for one brand's pinout** (often EVGA). Our Amazon CPU cable and SATA cable both **shorted** on the Segotep and tripped its protection. The PC wouldn't start until they were unplugged.
- **On this Segotep, the Amazon CPU cable worked when plugged into the PCIe port instead.** Meter it: at the CPU end, all 4 latch-side pins must be 12V and the opposite row GND.
- **SATA port pinouts differ between brands.** Looking into the PSU port with the latch up:

| | Left | Middle | Right |
|---|---|---|---|
| **EVGA top** | GND | 12V | GND |
| **EVGA bottom** | 5V | GND | 3.3V |
| **Segotep top** | 12V | GND | 5V |
| **Segotep bottom** | GND | GND | 3.3V |

To reuse an EVGA-pinout SATA cable, you have to repin it with a Molex Mini-Fit Jr (5557) depinning tool. Two staples work, and so does this 3D-printable tool: https://www.printables.com/model/469579-molex-5557-pin-removal-tool. **Meter the SATA plug before connecting any drive.**

## CPU / PCIe / SATA: what we measured on this unit

| Cable | Plugged into Segotep port | Reading at device end | Result |
|---|---|---|---|
| Amazon EVGA-style CPU 8-pin | CPU port | 12V **opposite** the latch, GND on latch side (reversed) | ❌ shorts, PSU trips |
| Same Amazon CPU 8-pin | **PCIe port** | 4×12V on latch side, 4×GND opposite | ✅ correct, boots |
| GPU PCIe 8-pin | PCIe port | 4×GND on latch side; opposite row 3×12V + sense GND at the +2 end | ✅ correct |
| Amazon EVGA-style SATA | SATA port | pins don't match (see table above) | ❌ shorts, PSU trips. Needs a repin |

So on this Segotep, **the CPU port doesn't match EVGA-style CPU cables, but the PCIe port does.** The SATA port doesn't match EVGA at all.

## Motherboard-end references (these are standard, so use them to check any cable)

- **EPS / CPU 8-pin (at the motherboard plug):** 4×12V (yellow) on the latch side, 4×GND on the opposite side.
- **PCIe 8-pin (at the GPU plug):** 4×GND on the latch side. Opposite row: 3×12V, plus 1 sense GND at the "+2" end.

If your cable's motherboard or GPU end doesn't match these, **don't plug it in**.

## Contributing

If you've measured a different Segotep model, open an issue or PR with your model number and readings.

---

Not affiliated with Segotep. No warranty. Measure twice, power once.
