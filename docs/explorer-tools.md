# Explorer tools

Six tools under Tools > Signal tools (`--signal-tools` build). All but Daisy and Waterfall pictures are receive only:
while one runs, the monitor session blocks PTT and every other transmitter; Back stops it and restores the channel. An
earlier build with the first four ran on a DM-32UV. Daisy, Waterfall pictures and the current Spirit box have been tested
on the host simulator only: nothing here has been transmitted by a radio yet.

Band keys, in Band waterfall and Night watch:

| Key | Band | MHz |
| --- | --- | --- |
| 1 | 2 m ham | 144-146 |
| 2 | 70 cm repeaters | 438-440 |
| 3 | PMR446 | 446.000-446.200 |
| 4 | Airband | 118-137 |
| 5 | Marine VHF | 156-162.025 |
| 6 | LPD433 | 433.075-434.775 |
| 7 | FM radio | 87.5-108 |
| 8 | CB | 26.965-27.405 |
| 9 | Balloons | 400-406 |

- **Band waterfall**: OK listens to the marked signal and OK again goes on sweeping. Up / Down move the marker, 0
  switches to waterfall only, P1 / P2 jump to the previous / next signal. Up to 208 columns, one for each measured
  frequency (airband 4, balloons 3 and marine 2 share one). Colors follow the band's own noise; what lies between two
  measurements is blended.
- **Night watch**: every frequency heard, how many separate transmissions, first and last time, strongest level. Runs
  while its screen is open. The log holds 32 frequencies and stays when you leave the screen, but not after power off.
  0 twice clears it. Times need the radio's clock; without it the log says how long ago.
- **Waterfall pictures**: draws a picture on the audio waterfall of whoever listens: every line is a chord, one tone for
  each lit dot (`core/radio/airpic.c`, 80 x 80 dots, 438-2906 Hz, 12 s). `*` plays it on the speaker, OK sends it on the
  typed amateur frequency after listening, with the microphone muted. Up / Down: for a waterfall that runs down or
  sideways. No callsign is sent: identify by voice. Whether such pictures are allowed depends on the country.
- **Spirit box**: hops through broadcast FM. The band on top, below it a waterfall of what was heard. OK asks: the speaker goes quiet, the microphone's level (never recorded or
  sent) tells when the question is over, then it sweeps, stops on a station for 8 s and shows a word. The word is drawn
  by lot from the received levels: it is for fun. OK again ends the question at once, 3 holds a station, Up / Down speed
  (300 ms - 2 s; the FM receiver is mute for a moment after each tuning, so shorter hops were silent), 1 order,
  2 stations only (it skips the frequencies it found empty) or everything
- **Signal hunter**: stays on one frequency, the channel's own or the one heard in Band waterfall (0 there), and measures
  it ten times a second. The beeps come faster and higher as the signal gets stronger; WARMER / COLDER compares this
  second with two seconds ago. OK starts a new best, 1 changes the sound (beeps, the radio's audio, silent), Up / Down
  tune by 12.5 kHz. Right beside the transmitter the receiver overloads and every direction looks the same: 2 listens
  12.5 or 25 kHz beside the signal, where it is weaker.
- **Daisy**: transmits "Daisy Bell" (1892, public domain) as narrow FM tones, then the callsign in Morse, simplex on the
  frequency you type (145.525 until then) at the current power. The channel comes back afterwards. OK sends after half a
  second of listening; OK, Back or PTT stops. * plays it on the speaker only (on any idle channel), Up / Down choose the first line (7 s) or the
  whole chorus (29 s). It refuses outside 144-146 and 430-440 MHz, on a busy frequency, while scanning, and when the radio
  name is not a callsign in capitals. Whether music is allowed on amateur bands depends on the country: check first.

One receiver visits the frequencies one after another (at least about 40 ms each), so short transmissions are missed, most
of all on the wide bands.
