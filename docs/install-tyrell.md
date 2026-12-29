# Install Tyrell on a Baofeng DM-32UV

Only for the **DM-32UV**. At your own risk: writing firmware can leave a radio that does not start until it is restored.

You need a charged battery, the programming cable, and Chrome or Edge on a computer. Download
`rfoundry-dm32-....bin` from the [latest release](https://github.com/Hrasvx/Tyrell-DM32UV/releases/latest).
The installer is the original project's web page; it also makes the backup that brings your old firmware back.

1. Close the Baofeng CPS. Plug the cable straight into the computer. Radio on, normal FM channel, no scan or dual watch.
2. Open the [web installer](https://donttellmeimcute.github.io/dm32-web-cps-flasher/en/flash/) and read its notice.
3. Choose **Install**, not Update: Update puts the original project's firmware on. Radio: Baofeng DM-32UV.
4. Firmware preset **Custom**, open **Use my own firmware build** and pick the .bin. Leave the manifest empty. It must say "Ready".
5. **Choose Cable** and follow the page. A dark screen is normal.
6. Tick **Program Memory** and **All channels and settings**, press **Back Up and Verify**. It can take half an hour.
   Keep the .zip safe and private: it is the way back, and it holds your channels.
7. Look at **Voice codec (DMR)**: it should say the codec is intact and kept, or transferred. The release does not contain the
   codec; the installer takes it from your own radio. If it says "No codec found", stop and use your backup of the factory firmware.
8. Press **Install**. Leave the radio and the cable alone until it says "Installation complete and verified".

Then check FM on a channel you know, that your channels are there, and that a DMR channel has sound. The tools are under
**Tools > Signal tools**; [Tyrell SDR](https://hrasvx.github.io/Tyrell-DM32UV/) runs in the browser.

## Back to the old firmware

In the web installer: Troubleshooting > Return to a previous firmware > Restore from Backup, with the .zip from step 6.
If the radio does not start: turn it off, connect the cable, hold PTT and SK1 while turning it on until the green
LED lights, then restore the same way.
