# OnePlus 8 Gen 3 ARB Unbrick Guide

This repository contains instructions for recovering hard-bricked OnePlus devices based on the Snapdragon 8 Gen 3 platform (SM8650) with ARB (Anti-Rollback) enabled.

## WARNING: COMPATIBILITY ONLY

This method is strictly for devices with ARB enabled. It has been tested and confirmed to work on the following firmware versions:
- 16.0.3.500
- 16.0.5.700
- 16.0.7.XXX
- and higher (XXXXX)

Do not attempt this on older versions without ARB, as it may result in a permanent hard brick.

## Verified Devices
- OnePlus Ace 5
- OnePlus 13R (Indian variant)
- OnePlus Ace 3 Pro
- OnePlus 12
- ....

## Required Files

All necessary files and tools can be downloaded from the **[Releases](https://github.com/KSN2redawew/OnePlus-8Gen3-ARB-Unbrick/releases)** section of this repository.

1. **8gen3-arb.zip** (Contains specific firehose files)
2. **OPLUSEDLTOOL.zip** (Flashing tool)
3. **Qualcomm HS-USB QDLoader 9008 Drivers**
4. **Firmware Image** (e.g., version 16.0.3.500)

## Unbrick Instructions

### Phase 1: Preparation
1. Download all required files from the Releases section.
2. Extract the firmware and the flasher tool to a convenient folder on your PC.
3. Install the Qualcomm QDLoader 9008 drivers.
4. Launch `OplusEdlTool.exe`.

### Phase 2: Firehose Configuration
In the tool interface, you must select three specific files in the corresponding panels:
- **Programmer:** Select `OPPO_SM8650_New_Chimera_V1.0.21_patch5.melf`
- **Digest:** Select `OPPO_8Gen3_Digest.elf`
- **Sign:** Select `OPPO_8Gen3_Sign.bin`

### Phase 3: Entering Firehose Mode
1. After selecting the files, click the **Enter firehose** button.
2. Connect your powered-off phone to the PC while holding the **Volume Down (-)** button.
3. If successful, the log will display: "Firehose mode entered successfully!".

### Phase 4: Flashing the Firmware
1. Select your firmware images (IMAGES folder).
2. Select all `raw` files.
3. **CRITICAL STEP:** Manually UNCHECK or REMOVE the **persist** partition from the list. Do not flash the persist partition.
4. Click the **Start flash** button.

### Phase 5: Finalizing
After the flashing process is complete, the device will likely enter a bootloop. This is expected behavior. To fix this, you must flash the remaining components using **super_flasher**.

## Credits
- Based on the original guide from **4PDA**.
- File provided by **NicosXRus**.
- Tested by **_azure_** and **TheBACKTRACK**.
