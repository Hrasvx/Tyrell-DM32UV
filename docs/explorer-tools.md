# Explorer tools

Eight tools under Tools > Signal tools (`--signal-tools` build). All but Daisy and Waterfall pictures are receive
only: while one runs, the monitor session blocks PTT and every other transmitter; Back stops it and restores the
channel. An earlier build with the first four ran on a DM-32UV. Live globe ran on one too, before its last small
fixes. Daisy, Waterfall pictures, Smart scan and the current Spirit box have been tested on the host simulator only:
nothing here has been transmitted by a radio yet.

Band keys, in Band waterfall, Night watch and Smart scan:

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
- **Smart scan**: scans one band (keys 1-9 as above) and learns which frequencies are used where you are: up to 24 of
  them, with how often each was heard (`core/radio/smartscan.c`). Every fifth measurement goes to a learned one, busy ones
  more often; the others go through the band in order, so new ones are still found. It stops on a signal, stays 2.5 s
  after it ends for the answer, then goes on. OK on a signal stays there, OK again goes on, Up / Down go on at once, 0
  never stops there again. While scanning OK pauses, Up / Down move the list, 0 twice forgets everything. A signal that
  never ends is left after a minute. Digital calls are heard as a buzz. What it learned is kept with the settings (a page
  of its own in their log, which other firmware skips) and saved on leaving and every ten minutes.
- **Live globe**: the Earth as the sun lights it now and the satellites of the TLE store (up to 20) where they are now,
  each with the way it came (`core/satellite/globe.c`, `core/ui/globe_ui.inc`). Up / Down choose one, OK follows it or
  lets the Earth turn, 1 runs time 60 times faster, 0 opens it in the Satellite screen and tunes the radio to it. The
  circle is where it is above the horizon; it and the marker turn green when that includes you. The marker is the GPS
  position, or Greenwich without one. Needs the time from GPS once after switching on, and orbit data no older than the store
  accepts; without the time the Earth turns alone. Outlines are drawn by hand (`tools/make_earth.py`), so small islands
  are missing. Very far satellites are drawn closer than they are.
  While the backlight is off it rests, to save the battery. The satellites come from the flasher's Satellite TLE Update.

One receiver visits the frequencies one after another (at least about 40 ms each), so short transmissions are missed, most
of all on the wide bands.
