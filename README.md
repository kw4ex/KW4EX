# KW4EX — station software

Open-source tools I use to tie my **Elecraft KPA1500** amplifier, a
**FlexRadio FlexControl** tuning knob and an SDR program together. Written for
operators, not programmers: each one comes with a step-by-step guide.

## For Zeus SDR (Windows, Mac, Linux, Raspberry Pi)

Add-ons ("community features") that install from inside Zeus.

| | Latest | Get it |
| --- | --- | --- |
| **Elecraft KPA1500** — meters and buttons for the amp and its ATU; works with a FlexRadio too; the amp follows the VFO; Standby on Tune; "No antenna?" warning; a browser page for your computer, tablet or phone; power-on over the network | 1.4.4 | [**Download**](https://github.com/kw4ex/kpa1500-for-zeus/releases/latest) · [Guide (PDF)](https://github.com/kw4ex/kpa1500-for-zeus/blob/main/docs/guides/KPA1500-for-Zeus-guide.pdf) |
| **FlexControl Knob** — VFO tuning, AF volume, AGC gain and more; every press programmable | 1.0.1 | [**Download**](https://github.com/kw4ex/flexknob-for-zeus/releases/latest) · [Guide (PDF)](https://github.com/kw4ex/flexknob-for-zeus/blob/main/docs/guides/FlexControl-Knob-for-Zeus-guide.pdf) |

**How to download a Zeus add-on:** click its **Download**, scroll to **Assets** at the bottom of that page, and
click the file for your computer (the page has a table saying which). Don't click "Source code", and don't
unzip it. Older versions are on each add-on's Releases page.

More about each add-on: **[kpa1500-for-zeus](https://github.com/kw4ex/kpa1500-for-zeus)** · **[flexknob-for-zeus](https://github.com/kw4ex/flexknob-for-zeus)**

## For FlexRadio SmartSDR (Windows only, experimental)

| | Latest | Get it |
| --- | --- | --- |
| **KPA1500 SmartSDR Bridge** (experimental) — SmartSDR sees the KPA1500 as a **Power Genius XL** amplifier and a **Tuner Genius XL** tuner: meters, Operate/Standby, tuner Operate/Bypass/Tune, the amp follows your transmit frequency, C1/L/C2 bars; no serial cable; one-click installer. Mac, Linux and Raspberry Pi versions are still being tested. | 2.51 | [**Download**](https://github.com/kw4ex/kpa1500-smartsdr-bridge/releases/latest) · [Guide (PDF)](https://github.com/kw4ex/kpa1500-smartsdr-bridge/blob/main/docs/guides/KPA1500-SmartSDR-Bridge-guide.pdf) |

## For Thetis and NereusSDR (Windows only)

| | Latest | |
| --- | --- | --- |
| **KPA1500 SDR Bridge** — the KPA1500 with **Thetis or NereusSDR** (and Thetis HL2, SDR-VST3): an Applet window with meters, buttons and knob info, Thetis windows, safe TUNE, "No antenna?" protection, browser control panel, FlexControl knob support, LP-100A readings, one-click installer | 2.49 | [**Download**](https://github.com/kw4ex/kpa1500-sdr-bridge/releases/latest) · [Guide (PDF)](https://github.com/kw4ex/kpa1500-sdr-bridge/blob/main/docs/guides/KPA1500-SDR-Bridge-guide.pdf) |
| **FlexControl Knob for Thetis** — the FlexControl knob for Thetis, Thetis HL2 and SDR-VST3 with **no amplifier needed**: VFO tuning, AF volume, AGC gain and more; every press programmable; browser panel and Thetis window | 1.0.0 | [**Download**](https://github.com/kw4ex/flexknob-sdr-bridge/releases/latest)· [Guide (PDF)](https://github.com/kw4ex/flexknob-sdr-bridge/blob/main/docs/guides/FlexControl-Knob-for-Thetis-guide.pdf) |

## KPA Bridge — Thetis and FlexRadio in one program (Windows, Mac and Linux, experimental)

Essentially the **KPA1500 SDR Bridge** and the **KPA1500 SmartSDR Bridge** combined into one program. Use it with Thetis, NereusSDR, Thetis HL2 or SDR-VST3, with a FlexRadio running SmartSDR, or with both (one radio on the air at a time). The two bridges above stay available.

| | Latest | Get it |
| --- | --- | --- |
| **KPA Bridge** (experimental) — the KPA1500 with **Thetis, NereusSDR, Thetis HL2, SDR-VST3 and FlexRadio SmartSDR** (the amplifier appears as a PGXL and the tuner as a TGXL). The amplifier follows the radio you last tuned or transmitted on. One-click installer, one shortcut that starts and stops the bridge, Applet window, browser control panel, and a **Radio program check and a Text size choice for the Thetis buttons** that says what to switch on in SDR-VST3 or Thetis when the bridge cannot reach it. Design and on-air testing by KW4EX. | 3.0i (experimental) | [**Download**](https://github.com/kw4ex/kpa-bridge/releases/latest) · [Guide (PDF)](https://github.com/kw4ex/kpa-bridge/blob/main/docs/guides/KPA-Bridge-guide.pdf) · [Project page](https://github.com/kw4ex/kpa-bridge) |

## Stand-alone tools for amateur radio

No amplifier and no SDR program needed.

| | Latest | Get it |
| --- | --- | --- |
| **RFI Trail** (testing) — the successor to RF Noise Map. Drive a route with up to **four radios** (an **SDRplay**, a **Hermes Lite 2**, an **ANAN** or **FlexRadio**, **CAT radios**, and low-price **RTL-SDR dongles**, in any mix; any radio can serve any of the four slots) plus a GPS; it logs the signal about every 10 feet on up to 4 frequencies and draws a street map of dots from blue (weak) to red (strong), so you can find noisy power lines and poles. Live panadapter with sound and recording, practice mode, one-click installers for Windows and Mac, built-in help and health check. The Hermes Lite 2, SDRplay, ANAN and FlexRadio have been run on real radios; RTL-SDR and CAT support has only been tried with simulated radios. With thanks to Jeff Stuparits, W4DD. | 3.0.0w (testing) | [**Download**](https://github.com/kw4ex/RFNoise-Mapping/releases/latest) · [User guide (PDF)](https://github.com/kw4ex/RFNoise-Mapping/blob/main/docs/guides/RFI_Trail_User_Guide.pdf) · [Project page](https://github.com/kw4ex/RFNoise-Mapping) |
| **CallPaint** (experimental) — paint your callsign or a short message on another station's waterfall (spectrum painting), with an optional CW ID in the same sound file. Pick the text height and picture speed, listen first, then put the file into a **Thetis** Voice Record/Play slot or the WaveList Player; a menu shows and manages the files you made and the ones in Thetis (nothing is ever deleted from Thetis). **It makes sound files only and cannot transmit**, and playing one in Thetis can key your transmitter, so read the Safety part of the guide first. Windows and Mac installers; needs Python 3.8 or newer. Design and on-air testing by KW4EX. | 0.4.0d (experimental) | [**Download**](https://github.com/kw4ex/callpaint/releases/latest) · [Guide, Windows (PDF)](https://github.com/kw4ex/callpaint/blob/main/docs/guides/CallPaint_Guide.pdf) · [Guide, Mac (PDF)](https://github.com/kw4ex/callpaint/blob/main/docs/guides/CallPaint_Mac_Guide.pdf) · [Project page](https://github.com/kw4ex/callpaint) |

## Good to know

- **Only one program should control the amplifier at a time.** Use the Zeus
  feature *or* the KPA1500 SDR Bridge, not both at once.
- **The KPA1500 SmartSDR Bridge also controls the amplifier.** Run only one bridge at a time (SmartSDR bridge
  or SDR bridge); each closes the other when it starts. Don't combine it with the Zeus feature.
- **KPA Bridge (experimental) also controls the amplifier.** Run only one bridge at a time (KPA Bridge, SDR bridge or SmartSDR bridge); each closes another that is running when it starts. Don't combine it with the Zeus feature.
- **Only one program can use the FlexControl knob at a time.** If you have both
  the KPA1500 SDR Bridge and *FlexControl Knob for Thetis*, switch off the knob in
  the bridge (the knob program's instructions show how).
- **RF Noise Map needs each radio to itself.** Close other SDR programs (SDRuno, SDRconnect, Thetis and similar) first; it can list and close them for you. The Hermes Lite 2 connects by network cable and needs no driver; RTL-SDR dongles need a one-time driver step (the guide shows it).
- Questions or problems: open an issue on the program's page.

## No warranty — use at your own risk

Everything here is shared by one radio operator, **as is**. There is **no
warranty of any kind**: no promise that it works, that it is safe, or that it
suits your equipment or purpose. Amplifiers, radios and antennas can be
damaged, and RF can be dangerous. You are responsible for checking that it
behaves correctly with your own station and for operating within your license.
The author is not liable for any damage or loss. Not made, approved or
supported by Elecraft, FlexRadio, SDRplay, Telepost, Thetis, NereusSDR, Apache Labs, Apple or Zeus.

73 de KW4EX
