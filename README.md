# AutoX HolyGrail Tools

Recovery and support tools for Mazda infotainment units (CMU), by AutoX.

HolyGrail is a recovery binary for Mazda CMUs (made by JCI/Visteon) that are bricked or stuck rebooting. It uses North American (NA) firmware as its base and works with all regions except China.

**[Download HolyGrail](https://github.com/AutoXTools/AutoX-HolyGrail-Tools/releases)** - use **V5**, the stable version.

Already on 74.00.324? See [AutoX System Tools](#next-step-autox-system-tools) for plugins and extra features.

## Versions

| Version | Status | What changed |
| --- | --- | --- |
| V6 | Pre-release | Aims to fix updates that stop and reboot at 99%. More testers are needed to confirm it. |
| **V5** | **Stable (recommended)** | Checks the GPS SPI NOR flash chip. A bad GPS flash chip stops the update at 3%. |
| V4 | Older | Lets the update continue if bad memory is found. Adds logging. |
| V3 | Older | Checks the onboard 4GB flash memory and stops the update if it finds bad memory. |
| V2 | Older | Adds `checksum_result.txt` if it is missing. The update needs this file. Fixes the reboot at 2%. |
| V1 | Older | First version, based on 59.00.504A. |

HolyGrail does not repair faulty hardware. The hardware checks only tell you about a problem.

## Supported platform

| | |
| --- | --- |
| **Infotainment system** | Mazda Connect (MZD Connect), Gen 1 |
| **Model years** | 2014-2021, depending on the model. In some regions, some 2022 and 2023 models may also have it. |

**Go by the system in your car, not the model year.** The changeover dates differ by model and region:

- **Start:** The Mazda CX-5 received MZD Connect with a refresh partway through 2015, so two 2015 CX-5s can have different systems.
- **End:** Some models moved to the Gen 2 system earlier than others. Gen 2 is not covered by these tools.

If you are not sure which system you have, [open an issue](https://github.com/AutoXTools/AutoX-HolyGrail-Tools/issues) with a photo of the screen before you start.

## Region compatibility

| Region | HolyGrail status |
| --- | --- |
| North America (NA) | Supported |
| All other regions except China | Supported |
| China | Not available. A Chinese version may follow in 2027. |

HolyGrail uses NA firmware as its base, but it works on units from the other supported regions too. You install your own region's firmware in the last step of the update path.

**Chinese Mazda CMUs:** The current version does not work with these units because their design is very different. We may work towards a Chinese version in 2027, but it is not confirmed.

## What you need

- A chip writer (the video uses a CH341A), to write the binary to the onboard SPI NOR chip
- A 16-pin chip clamp (SOIC16/SOP16 clip), to connect the chip writer to the chip
- A USB drive, 32GB or smaller, formatted as FAT32
- [70.00.100 NA reinstall file](https://drive.google.com/drive/folders/1rOGXTdUylGDcG2R4rN6COIRTW5QhwUEx?usp=drive_link)
- The 74.00.324 firmware for your region (see below)

### Where to get 74.00.324

Download links are in the description of the [CMU upgrade video](https://www.youtube.com/watch?v=bPIxVoIsrDw). Pick the file for your region:

| File code | Region |
| --- | --- |
| NA | North America |
| EU | Europe and the UK |
| 4A (ADR) | Australia, New Zealand, Middle East, Thailand, South Africa and Oceania |
| JP | Japan (no download link available) |

A JP firmware version exists, but we do not have a link to it. If you have one, please [open an issue](https://github.com/AutoXTools/AutoX-HolyGrail-Tools/issues).

AutoX does not own or host these firmware files. Use them at your own risk.

## Update path

1. **HolyGrail:** write the binary to the SPI NOR chip. [Watch the video](https://youtu.be/bYIys_6P958) for how to do it.
2. **70.00.100 NA:** install it from the USB drive. Use the NA file for this step, whatever your region. Files from other regions will not work here.
3. **74.00.324 for your region:** once the unit boots normally, install your regional firmware.

**The failsafe file is not required for recovery with HolyGrail.** For 70.00.100 NA, you only need the reinstall file. The fully supported failsafe comes with the single-file build of 74.00.324.

## Next step: AutoX System Tools

Once your unit is running 74.00.324, you can add more features with AutoX System Tools. Its plugins include:

- **Native recovery services**
- **Drive and log tools**
- **Fast boot enhancements**
- **System customization**

**[Download AutoX System Tools](https://github.com/AutoXTools/AutoX-System-Tools/tree/Release-Branch)**

It requires Mazda Connect software 74.00.324 or newer. Follow the install steps in that repository.

## Known issues

- Some users report that the update reboots at 99% without finishing. V6 aims to fix this and is still being tested.

## Before you flash

Writing firmware can leave a unit unable to boot. Before you start:

- Read and save a full backup of your unit's original contents, and verify it.
- Confirm that your car has Gen 1 MZD Connect and that the unit is not a Chinese Mazda CMU.
- Have the 74.00.324 firmware for your region ready.
- Remove the navigation (NAV) SD card. A faulty card can cause reboots.
- Keep the power supply stable until the write and verification finish.

You use these tools at your own risk.

## Support

Found a problem or have a question? [Open an issue](https://github.com/AutoXTools/AutoX-HolyGrail-Tools/issues) and include:

- Your car's model and year
- The unit's region and firmware version
- The HolyGrail version you used, and the percentage where the update stopped
- What you did, and what the unit does now

## Disclaimer

AutoX is an independent project. It is not affiliated with or endorsed by Mazda. Mazda is a trademark of its respective owner.

