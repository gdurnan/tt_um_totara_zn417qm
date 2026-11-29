## How it works

The ZN417QM is a tuned radio frequency (TRF) receiver after Ferranti's ZN414/ZN416, in SKY130, with two modes chosen by
ui_in[0] (EL) and a differential tap before the detector for an external I/Q sampling detector.

- **EL = 0: medium wave and HF to 40 m (the ZN417Q).** The tuned circuit (off chip) feeds CMOS inverter gain stages,
  AC coupled through MiM capacitors, with their gain set by polysilicon feedback resistors. Automatic gain control
  (AGC) damps the tuned circuit and turns down stages 2 and 3 as the signal grows.
- **EL = 1: the 100 kHz eLoran receiver core.** Four full-impedance stages; the gain is set from the AGC pin and the
  tuned circuit is never damped.

An NMOS source follower detects the envelope (detector out). The carrier before the detector goes to two inverting
drivers in series: TAP is the carrier inverted, TAPN is TAP inverted again. The two are in antiphase (180 degrees) with
matched amplitude. They are not in quadrature: the 90 degrees for I and Q come from the sampling detector's clock.

The layout was placed and routed by totara with its sensitive nets kept apart: the RF input from every later gain node,
and each stage's input from its own output and every later stage's input and output, counting the two sides of each
20 pF coupling capacitor as one node. In the extracted layout the RF input couples to no later gain node, and the
receiver's gains stay within 0.9 dB of the same circuit with no layout coupling at all, in band and out of band.

## How to test

Connect (off chip):

| Pin   | Name | Connect |
|-------|------|---------|
| ui[0] | EL   | 0 V for medium wave / HF, 1.8 V for eLoran |
| ua[0] | RF in | the top of the tuned circuit, with its damping resistor across it (below) |
| ua[1] | bias | the bottom of the coil, and 10 nF to 0 V |
| ua[2] | detector out | 100 pF to 0 V |
| ua[3] | AGC  | medium wave / HF: 1 uF to 0 V. eLoran: a voltage that sets the gain, 1.8 V = full gain |
| ua[4] | TAP  | the carrier before the detector, inverted (couple it through a capacitor) |
| ua[5] | TAPN | TAP inverted (couple it through a capacitor) |

Tuned circuits used in simulation, and the gain from the coil's EMF to TAP after layout (tt corner, 27 C, with Tiny
Tapeout's 500 ohm / 5 pF path from each pin to its pad, 10 pF on TAP and TAPN):

| Band | Coil | Capacitor | Across it | EL | Peak gain |
|------|------|-----------|-----------|----|-----------|
| medium wave, 1 MHz | 200 uH | 120 pF | 150 k | 0 | 88.2 dB, 8.7 kHz wide |
| 40 m, 7.05 MHz | 2.2 uH | 224 pF | 5.8 k | 0 | 81.6 dB |
| eLoran, 100 kHz | 2.5 mH | 987 pF | 8.2 k | 1 (AGC pin 1.8 V) | 104.3 dB, 19.5 kHz wide |

Couple a signal generator loosely into the coil, or tune to a station, and look at TAP and TAPN together on a scope:
the same carrier, upside down from each other.

## External hardware

A tuned circuit for the band (ferrite rod for medium wave), the capacitors above, and an I/Q sampling (Tayloe) detector
on TAP and TAPN: a dual 4:1 analog switch (FST3253) with 4 x 6.8 nF, clocked by a divide-by-4 (2 x 74AC74) from a local
oscillator at four times the carrier. A scope or an audio amplifier on detector out is enough to see it work.
