# Tyrell SDR

A web page that uses the DM-32UV as a receiver over its programming cable:
[hrasvx.github.io/Tyrell-DM32UV](https://hrasvx.github.io/Tyrell-DM32UV/). It needs Chrome or Edge on a computer. The page is one file,
[index.html](index.html): save it and it works offline too. Nothing is sent anywhere.

## Connect

1. Install firmware built from this repository ([how to build](build.md)). Other firmware has no such command.
2. Turn the radio on, on an FM channel, with no tool open and no scan. Plug in the programming cable and close the CPS.
3. Press **Connect the radio** and choose the cable.

## Use

| Do this | It does this |
|---|---|
| Choose a band | Sweeps it, about 30 frequencies a second: 2 m takes 5 s, the airband 25 s |
| Click a signal | Tunes there and plays the sound on the PC. The waterfall waits |
| Left / Right arrow | One step down / up |
| Esc or Back to sweep | The waterfall goes on |
| Drag across a part | Sweeps only that part, faster. Whole band goes back |
| Record | Saves the sound as a .wav file |

- Airband is AM, everything else narrow FM. Broadcast FM plays only on the radio's own speaker. Digital voice is not decoded.
- The transmitter is blocked while the page has the receiver.
- Disconnect, a key on the radio or pulling the cable gives the radio back, the last within 5 seconds.

## How it works

The radio side is `CONFIG_PC_RX` (`core/debuglink/debuglink_pc_rx.c`, `core/radio/pc_rx.c`, added by
`integration/current/explorer-tools.patch`): the band sweep of the [explorer tools](explorer-tools.md) and the demodulated sound
as 4-bit ADPCM at 8 kHz, over the debug link at 115200 baud. The protocol is in `docs/spec/debuglink.md`, section 3.31, of the
prepared source tree.
