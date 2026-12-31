---
layout: default
title: RetroTINK-4K / 6X Experimental Firmware
---

<h1 align="center" style="margin-top: 0px;">RetroTINK-4K / 6X Experimental Firmware</h1>

<p style="margin:30px;"></p>

<h2 align="center" style="margin-top: 0px;">⚠️ CAUTION: Read carefully before proceeding ⚠️</h2>

<p style="margin:10px;"></p>

### For the initial update from the launch 1.0 RC26 firmware, it is recommended to update using the reset button method rather than through the menu.

<p style="margin:10px;"></p>

## THE FIRMWARE CONTAINED IN THIS DIRECTORY IS PRE-RELEASE. PROPER FUNCTIONALITY IS NOT GUARANTEED, AND FEATURES MAY STILL BE IN DEVELOPMENT.

<p style="margin:20px;"></p>

## Instructions️

1. Power off your RetroTINK-4K and remove the SD card.
2. Insert the SD card used for your RT4K into the SD card slot on your computer. If your computer doesn't have an SD card slot, you can connect it using the provided USB adaptor.
3. Download the .zip file of the firmware you want from the RetroTINK website.
4. Extract the contents of the .zip file to the SD card's root directory. Be sure to replace the existing "rt4kup.bin" file, as this is used to determine which firmware to install.
  - If you intend to update via the RT4K's menu, do not delete the old \*.rbf firmware file. If you do, you'll be forced to update via the Reset button method (see Step 6 below for how to do this).
5. Remove the SD card and insert it into the SD card slot on the RetroTINK-4K.
6. There are two methods for initiating the firmware installation. The RT4K installs firmware based on the "rt4kup.bin" file.
  - Option 1: Power on the RetroTINK-4K, then go to Advanced Settings > OSD/Firmware. In the Firmware update section, select "Check SD Card" to scan for the firmware file, then confirm that you want to install it.
  - Option 2: Hold down the blue Reset button on the back of the RetroTINK-4K, then power it on. The firmware installation will begin automatically. **NOTE: As of experimental firmware 1.6.0, if you wish to use the reset button method, you must unplug the RT4K from power, hold the reset button, and plug the power back in.**
  - If the LED blinks red, an install error has occurred. Check the files on the SD card and try again.
7. The RT4K will reboot for about 40 seconds, with the front LED flashing pink and then blue. Once done, it will power on again as normal with a green LED. You're done!

All custom profiles, CSC files, banner images, input modes, mask overlays and modelines will be kept, as those are stored on the SD card instead of on the RT4K itself.

<p style="margin:41px;"></p>

## Version 1.99.39 (2026-12-31)

### [Download](https://cdn.jsdelivr.net/gh/retrotink-llc/firmware@main/RetroTINK-4K/Experimental/rt4k_199390.zip)
CRC-32: `5197CA29`  
SHA-256: `ab819aac71e3ec45efc53eedd53a2efecb662af4916f896eb4b57e9ee6048f91`

### Changelog:
- 4K Pro: Super-xBR now works on sources up to 1920 pixels wide, including 1080p at 4K output. Until now it stopped at 1012 pixels. To turn it on, open Processing/Effects and set Smoothing, Algorithm to Super-xBR
- All models: Color Correction now takes CIE xy coordinates instead of raw XYZ matrix values. The white point can be set with either the White Temp control or its x and y coordinates. Existing CSC files and the picture are not affected: the underlying math is the same
- All models: Fixed extra black screens when selecting an HDMI input. The output could switch to 50 Hz and back before the picture appeared
- 4K Pro: Fixed a garbled picture on 240p and 480i sources with the Horizontal Blur "Cut-Off Freq" set near 13.5 MHz
- 4K Pro: Fixed torn frames at 120 Hz output with Film Mode and "Dejudder 24 Hz" when Sync Lock is set to Gen Lock or Frame Lock

<br/>


## Version 1.99.37 (2026-12-29)

### [Download](https://cdn.jsdelivr.net/gh/retrotink-llc/firmware@main/RetroTINK-4K/Experimental/rt4k_199370.zip)
CRC-32: `5CEC33D8`  
SHA-256: `25affc0c765e41e8e9c3a2923d789ad97df5af9887dfa3cce2d0ff35c468ffa2`

### Changelog:
- 4K Pro: Added Adaptive D-PLL, a new sync mode for 15 to 24 kHz RGB and component sources. In this mode the FPGA, not the video chip, is responsible for the video clock, sync processing, and line and frame timing
- To turn it on, open Advanced Settings, then RGB/Component ADC, and set "Assisted Sync" to "Adaptive D-PLL". "Assisted Sync" replaces the "Wide Tolerance" menu item. The choices are Off (standard), Wide Tolerance and Adaptive D-PLL (4K Pro)
- Use Adaptive D-PLL ONLY when needed, with the most poorly behaved systems. For general use, stay on Off or Wide Tolerance
- Start with Off. If the signal is bad, try Wide Tolerance. If it is still bad, try Adaptive D-PLL
- All models: Minor improvements to Wide Tolerance

<br/>


## Version 1.99.34 (2026-12-22)

### [Download](https://cdn.jsdelivr.net/gh/retrotink-llc/firmware@main/RetroTINK-4K/Experimental/rt4k_199340.zip)
CRC-32: `43E62E21`  
SHA-256: `feaf7c9d85bedcebbad2224817040bac9e98b81d1e44e1e40aa535218f415d16`

### Changelog:
- 4K Pro: xBR returns as Super-xBR in the Processing/Effects menu (Smoothing, Algorithm)
- Changed the HDMI input hot plug cycling and EDID loading
- Improved the limit check for custom output modes
- CRT effects: fixed jagged edges and broken lines on curved tube shapes in some output modes
- CRT effects: Breathing no longer makes the picture jump sideways in some output modes

<br/>


## Version 1.99.30 (2026-12-16)

### [Download](https://cdn.jsdelivr.net/gh/retrotink-llc/firmware@main/RetroTINK-4K/Experimental/rt4k_199300.zip)
CRC-32: `DA2E080A`  
SHA-256: `27598f08fdaba9cd871aa45b2a1b9fbfb8ff1d86a010e2cb0801b79f9be0be60`

### Changelog:
- CRT effects: the bezel now follows the pixel aspect ratio (PAR) of the output modeline, so on modes like 3840x1080 with PAR 2.0 its sides and corners look the same as at 4K

<br/>


## Version 1.99.29 (2026-12-12)

### [Download](https://cdn.jsdelivr.net/gh/retrotink-llc/firmware@main/RetroTINK-4K/Experimental/rt4k_199290.zip)
CRC-32: `D017CA27`  
SHA-256: `2201fee525f3ced9d704b167ba283a7c1b09d221ffde78428260961b7523b2a4`

### Changelog:
- Decimation changes are now seamless when advanced CRT effects are on
- Fixed an incorrect decimation factor in some Analogue Pocket modes when returning to the menu

<br/>


## Version 1.99.28 (2026-12-09)

### [Download](https://cdn.jsdelivr.net/gh/retrotink-llc/firmware@main/RetroTINK-4K/Experimental/rt4k_199280.zip)
CRC-32: `E4DC4C7F`  
SHA-256: `d0f49e896bd3800cad16e29058e93b1e7d5bd70d5ef75902f6f57ef428cc8174`

### Changelog:
- Added Analogue Pocket Dock support: in the HDMI Receiver menu, set A/DAC Enable to NTSC or PAL and the RT4K will present itself as the latest version of the Analogue DAC
- The RT4K analyzes the Pocket's picture to reverse the interpolation, estimate the core's original resolution and approximate aspect ratio
- A/DAC Auto-Decimate: Off keeps a high horizontal sample rate, best for CRT effects. On attempts to recover the core's original image
- Known limitation: the Pocket does not send the core name, so there is no way to load profiles automatically per core. This feature is best suited to generic CRT effects
- Known limitation: the Pocket rescales its picture for the DAC output, so the console's pixel aspect ratio is approximated, not exact as with a MiSTer over DV1
- Note: we are well aware that features like automatic profile loading are not possible with the current DAC design. However, RT4K DAC spoofing is not a feature supported by Analogue, so don't expect this to be addressed
- New mask mode, Spatial Soft (the option after Spatial Redist.): an enhanced Spatial Redistribution that softens the light between the stripes of aperture grille masks. Other masks look the same as Spatial Redistribution
- Fixed: garbage pixels near the top of the screen in some edge-case modes, such as PAL with Smooth I/P and a curved tube
- Fixed: with curvature on, interlaced and Fake Interlace sources now line up with the flat picture

<br/>


## Version 1.99.26 (2026-12-04)

### [Download](https://cdn.jsdelivr.net/gh/retrotink-llc/firmware@main/RetroTINK-4K/Experimental/rt4k_199260.zip)
CRC-32: `A2A893E8`  
SHA-256: `bfc78efaefe65081984f0e9640a62cabf9e4dfeeb92906b92f5f3ed78666307c`

### Changelog:
- Added the Simple composite encoding mode from the 4K CE and 6X CE to the 4K Pro, for composite blur without chroma/luma crosstalk artifacts
- Encoding now cycles through Off / Y/C Separate / Simple / Full, with Full exclusive to the 4K Pro
- Automatic spatial dithering to eliminate quantization-induced artifacts on dim objects with Corner Dimming and curved tubes, most visible in HDR modes

<br/>


## Version 1.99.24 (2026-12-01)

### [Download](https://cdn.jsdelivr.net/gh/retrotink-llc/firmware@main/RetroTINK-4K/Experimental/rt4k_199240.zip)
CRC-32: `DB011CD9`  
SHA-256: `487a6608ae54fc88192430ffc554ef44a7eda80d260763aa6d15dc41417a3561`

### Changelog:
- Minor adjustments to default centering and trimming between different scaling and filter modes
- Added simplified composite video and RF noise simulation to 4K CE and 6X CE. It works ONLY with standard definition sources (240p, 288p, 480i, 576i), not 480p, 720p, 1080i, 1080p or PC resolutions. The full composite simulation on the 4K Pro is not affected
- On the 4K CE and 6X CE, Cycles/Line, Comb Filter and Lock Phase show N/A. This is expected: the simplified simulation has no color carrier, so those settings do not apply
- Added S-Video mode: in Advanced CRT Effects, under Composite Video, set Encoding to Y/C Separate. It softens luma and chroma separately, without the ringing artifacts or luma/chroma cross talk of composite
- Note IIR filter (on the Pro) is intended for precision tuning of the video at the native sample rate. The various composite encoding options exist to also add blur but is much more aggressive and coarse, down sampling the image to standard 720 pixel wide encoded video

<br/>


## Version 1.99.23 (2026-11-29)

### [Download](https://cdn.jsdelivr.net/gh/retrotink-llc/firmware@main/RetroTINK-4K/Experimental/rt4k_199230.zip)
CRC-32: `63861F67`  
SHA-256: `19f11489d5b270b802db5ae6d2cfda839722690a4c8b992e4cc34174e3f7ad9d`

### Changelog:
- Further refinement of pvm style bezel reflections
- Recalculated near zone reflection based on calibration shots
- Added QS bit to EDID
- Infernal optimizations to reclaim resources consumed over the last few updates

<br/>


## Version 1.99.22 (2026-11-25)

### [Download](https://cdn.jsdelivr.net/gh/retrotink-llc/firmware@main/RetroTINK-4K/Experimental/rt4k_199220.zip)
CRC-32: `C510D1A5`  
SHA-256: `05848e001d21368e19050f4b27d1712d9da96d8ba9f63f23728ca0bd80d344db`

### Changelog:
- Fixed edge case where high sample rate curved mode caused some lines to shift

<br/>


## Version 1.99.21 (2026-11-23)

### [Download](https://cdn.jsdelivr.net/gh/retrotink-llc/firmware@main/RetroTINK-4K/Experimental/rt4k_199210.zip)
CRC-32: `611350F0`  
SHA-256: `ab4b9364394e8c19db8e4be13401161b04979f449a8a93b3794b6dbf98c787ac`

### Changelog:
- Added ability to control inner glow for non PVM bezels

<br/>


## Version 1.99.20 (2026-11-23)

### [Download](https://cdn.jsdelivr.net/gh/retrotink-llc/firmware@main/RetroTINK-4K/Experimental/rt4k_199200.zip)
CRC-32: `250F195D`  
SHA-256: `cba75807ec3a34f23215fdf52cba13901999028422e0249ecafb41ab58d35695`

### Changelog:
- Further rework of bezel rendering thanks to the calibration photos generously made by Keith Raney

<br/>


## Version 1.99.19 (2026-11-20)

### [Download](https://cdn.jsdelivr.net/gh/retrotink-llc/firmware@main/RetroTINK-4K/Experimental/rt4k_199190.zip)
CRC-32: `B9859916`  
SHA-256: `d99ba83c35cd236935513c9cc4cb1a9e4289b558d8ca7cc8d522def31e96ae85`

### Changelog:
- Edge Adaptive Deinterlacing added for RT6XCE and RT4KCE models: in Advanced Settings, Deinterlacer/Film, set Algorithm to Motion Adaptive, then pick an Interpolator: Edge Adaptive or Wide Edge Adaptive (two strength levels)
- Extended Bezel option (Advanced CRT Effects, Bezel Details): extends the bezel to the screen edges and fills the side bars with a soft reflection of the picture
- Corner mitre better adapts to reflections
- Improved sampling quality for most curvature modes
- PVM bezel: more even reflection with a thin highlight on the top and bottom inner edges, no more dark wall ends on smaller pictures
- Bezel size no longer changes when a game switches resolution (4:3 and 16:9)
- Corner Dimming now works with CRT Beam (Rolling) and Variable MPRT BFI
- Fixed CRT FX lighting that could freeze
- RT4KCE and RT6XCE: lines too wide for the output now scale down automatically instead of changing the output mode
- Custom modeline profiles now carry correctly between 4K and 6X models; 480p custom profiles fixed
- Smooth I/P adds CP 15kHz and SDP 15kHz options
- Fixed the "Check Sample Rate" flash with rotation enabled
- More reliable composite / S-Video re-lock after a signal drop

<br/>


## Version 1.99.14 (2026-11-11)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_199140.zip)
CRC-32: `4002528E`  
SHA-256: `df14e1424cb40d4f98b415fa4ffbaa5dd0aa750580fb80f3ff293e7b9c62d699`

### Changelog:
- New Bezel styles with more advanced geometry and lighting/reflection effects: Consumer, PVM, Slim and Rounded
- Bezel adds a sub menu with fine tuning of details: Bezel Thickness, Inner Border, Tube Corner, Mitre Light, Outer Rim, Refl. Spread, Refl. Inset and Corner Dimming
- RF noise has 7 levels (Pro only)

<br/>


## Version 1.99.12 (2026-11-06)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_199120.zip)
CRC-32: `F74A30C8`  
SHA-256: `5bcae7eec0b201bb809a0ab33683c9801c5c9ad4954a7b5cb19637efd0efab99`

### Changelog:
- CRT curvature, glass glow and bezel effects enabled for RoTATE, clockwise and counter-clockwise (RT4K Pro)
- Composite video simulation enabled for higher resolution sources such as 480p, 720p and 1080p (RT4K Pro)
- Note: the composite engine only has a limited time to process each line, so higher resolution sources need Vert. Pre-Scale, which captures only every 2nd, 3rd or 4th line (for example 1/2 for 480p, 1/3 for 720p, 1/4 for 1080p). This suits retro games that a console, scaler or emulator has line-doubled or upscaled, since Pre-Scale returns them to their original line count. If a source is too fast, Composite Video switches itself off and the on-screen message tells you why, and which Vert. Pre-Scale setting to use when one will help
- Glass glow no longer lights up lines skipped by Vert. Pre-Scale
- Composite video simulation and Vert. Pre-Scale now also work with RoTATE (RT4K Pro)

<br/>


## Version 1.99.11 (2026-11-03)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_199110.zip)
CRC-32: `F09B9CCF`  
SHA-256: `d07c1df215628c3607e523d1b555084bfd0226cabe3103a2eb6dc6aaf3b242e0`

### Changelog:
- Minor update reducing the base brightness of the bezel
- Bezel reflection strength can be increased to 200%
- Glass Glow capped to 50% (note: 50% is already extremely strong, realistic values are well under 10%)

<br/>


## Version 1.99.10 (2026-11-02)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_199100.zip)
CRC-32: `5B80DBC3`  
SHA-256: `324f98c3f1a7fc0dc7164f7af5aa9ed65691bf52afe13673600515bec6c4d9b5`

### Changelog:
- Fixed the CRT glow occasionally freezing on an old image until the unit was reset
- The Consumer bezel is a little thicker: a wider black inner border and a longer light fall-off
- New Bezel Size option, Crop: the bezel follows the picture (your crop settings) and Bezel Zoom adjusts around it
- Fixed a stepped dark edge that could show along the top or bottom of the picture near the corners with a strong glow

<br/>


## Version 1.99.9 (2026-11-01)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_19990.zip)
CRC-32: `4AAF4EA1`  
SHA-256: `631c49e35882332b4a456ac77c632658df04c158762d77e6a85f4bdbedb0832e`

### Changelog:
- Various bug fixes to the bezel and lighting: breathing no longer gets stuck in a loop, the lighting follows the picture with Int+ Vert. Pan, and the wavy pattern with positive crop values is gone
- The bezel's top and bottom now follow a shorter picture, and the black inner border is slightly wider
- Bezel Zoom now steps in 1 percent increments
- Added screenshots: Capture Input saves the source picture and Capture Output saves the output picture, as a PNG in the screenshots folder on the SD card
- Capture from the OSD/Firmware page, or with AUX 5 (input) and AUX 6 (output)
- The image pauses during capture: saving at the input source resolution is fast, but full 4K uncompressed output images may take some time
- HDR pictures keep their HDR tag

<br/>


## Version 1.99.8 (2026-10-31)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_19980.zip)
CRC-32: `C662FE56`  
SHA-256: `77d1d4f9e66e06f12b27b27b72c0ac346fdb313b1256962c69db4abf753d7c54`

### Changelog:
- Optimizations to bezel behavior: rounder outer corners, smoother corner reflections and a new bevel look
- Bezel Style is now On / Scatter (reflections only) / No Bezel, plus Off for the whole glass stage
- CRT effects can now run without the bezel: set Bezel Style to No Bezel
- New Bezel Zoom adjusts the bezel size, from -30 to +12 percent
- Reorganized the "Advanced CRT Effects" page into Tube, Bezel & Glass and Composite Video sections
- Lip Reflection is now Bezel Reflection, and the Status row is visible again on the 4K Pro

<br/>


## Version 1.99.7 (2026-10-29)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_19970.zip)
CRC-32: `F1BAC5C1`  
SHA-256: `f2059582a6ef05e8dc924b4594be3868818b1082fe0e318d70a0deb6966553d3`

### Changelog:
- New "Advanced CRT Effects" page on the 4K Pro, 4K CE and RetroTINK 6X
- Minor modifications to scaler to add tube curvature (spherical and cylindrical), glass glow / scatter, a bezel with reflections, tube sag / breathing and corner misconvergence
- 4K Pro also adds composite video simulation: encodes the picture to composite video and decodes it back using a virtual decoder (source must be 240p/480i/288p/576i)
- CRT effects work best with 240p and 480i sources using CRT Simulation
- 480p sources and Motion Adaptive deinterlaced 480i sources also work, with a more limited curvature range
- For CRT effects, use a linear light or HDR mode and regular scanlines (Energy Conservation does not support curvature)
- LCD Blending now also works at 480p and 576p on the RetroTINK 6X
- XBR is on hold for now on the 4K Pro

<br/>


## Version 1.99.5 (2026-10-20)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_19950.zip)
CRC-32: `C6313A57`  
SHA-256: `8db286aad4c34c3b8e627bf3d2f6d6d20948c0e089b0939cf494f98b3b2e2e58`

### Changelog:
- OSD scaling engine implemented
- The menus, on-screen keyboard and info messages now keep the same size and shape at every output resolution and refresh rate (high refresh rate modes such as 1080p144 and 1440p120 are no longer stretched)
- Custom modelines with a wide pixel aspect ratio (e.g. 3840x1080) now show the menus at the correct proportions
- Restored LCD Blending on the 4K CE and RetroTINK 6X

<br/>


## Version 1.99.2 (2026-10-18)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_19920.zip)
CRC-32: `74E7CE83`  
SHA-256: `1a764a5a07cdb21eedd72d1c0e311d77095c9aad7dbf27f134299989d9982822`

### Changelog:
- Added a serial command for burst I2C reads
- Non-4K Pro models use an alternative S/PDIF detection function to fix an issue where the menu incorrectly reports no signal

<br/>


## Version 1.99.1 (2026-10-16)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_19910.zip)
CRC-32: `7A690E36`  
SHA-256: `df0d6da41b94fe9c1f3daa904424d6523e64644e3d1053837f04f8d6d7d5362b`

### Changelog:
- Added support for HDMI 2.1 style extended EDID
- VRR gating no longer uses the strict VICs declared by the display's EDID
- True VRR pacing will engage as long as the frame rate is within the display's declared minimum and maximum
- However, this may result in some displays rejecting the modelines if they strictly enforce the declared VIC
- CRT Motion Clarity can now go negative (down to -12) for brighter output (but more blurry)
- This falls outside the reference GPU shader, so negative values may cause seams depending on the specific beam pattern and/or BFI rate

<br/>


## Version 1.99.0 (2026-10-15)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1990.zip)
CRC-32: `7D5B6BE8`  
SHA-256: `476cad225a8cab37317179690f416d5118d2584139f90f90c1ae05824eca0dbf`

### Changelog:
- Added Multi-frame Glow to CRT Beam BFI (4K Pro, off by default): the previous frame keeps trailing below the beam while the new frame is scanned in at the top, like taking a photograph of a CRT
- With Multi-frame Glow on, CRT Beam aligns with the Blur Busters / Timothy Lottes reference GPU shader
- CRT Beam "Beam Gain" is now "Motion Clarity" (0 to 12): the default (0) matches the default GAIN_VS_BLUR of the Blur Busters GPU shader; increasing Motion Clarity reduces blur at the expense of brightness

<br/>


## Version 1.98.2 (2026-10-13)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1982.zip)
CRC-32: `7AF748C9`  
SHA-256: `076d76d37081161c747c4b66023843b90a0140ae36fa12c06900d50b80e001bb`

### Changelog:
- Auto gain measures only active picture on post decimated pixels
- Fixed auto gain loop of death when used on no signal

<br/>


## Version 1.98.1 (2026-10-13)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1981.zip)
CRC-32: `B9E8DF75`  
SHA-256: `bcaaa29949c4738c54a0155c8d098df76259379645191a0dfbba89f9d6b871cb`

### Changelog:
- Revised CRT beam BFI mode
- Beam Steepness Smooth now aligns more closely with Blur Busters reference implementation
- Phosphor Glow replaced by Beam Gain; Beam Steepness is now Smooth / Sharp 1-6 / Hard
- VRR: sources slower than the output mode now run at their own rate instead of showing VRR Out of Range
- Inverse 3:2 now holds lock through brief processing pauses
- Fixed minor CSC coefficient rounding error in enhanced s-video
- Various menu, file browser and stability fixes
- Major infernal optimizations to reclaim resources consumed over the past few months

<br/>


## Version 1.96.1 (2026-10-10)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1961.zip)
CRC-32: `783ADB18`  
SHA-256: `a85bb16c2b7854d04bc043760a0e747c0b63ae4dd222cf0b64b179ce1dfb8916`

### Changelog:
- Fixed bug that dropped data in decimation factor 5x
- Further tuning of thresholds

<br/>


## Version 1.96.0 (2026-10-09)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1960.zip)
CRC-32: `B414787F`  
SHA-256: `0ad8c8c0fa5597ee054d87f45b882e3fc47c76a5fb26089678527aec5c71c8e5`

### Changelog:
- Second-generation inverse telecine engine for RT4KPRO with two field look back decorrelation analysis and multi-tap filter bank artifact detection
- Dual FPGA and MCU detection state machines for fast lock / unlock
- Result is significantly improved inverse 3:2 and 2:2 reliability
- For example, Final Fantasy X cutscenes should be nearly free of artifacts and adapt quickly to changing frame rates
- New inverse telecine engine does not need manually tuned thresholds (removed from menu)
- Minor fixes to the XBR smoother plus optimization to reduce the amount of resources used

<br/>


## Version 1.95.0 (2026-10-08)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1950.zip)
CRC-32: `5C1208FB`  
SHA-256: `28e46bd713d594dd798a42ec2bfe03bdbc258326fdea19c0353730b60844c564`

### Changelog:
- Many bug fixes for edge cases and rarely used modes and functions
- Cleaned-up HDMI output audio mute policy: no more garbage audio when no valid audio input is present
- Improved handling and scaling of content when 1080i is selected as the output mode
- Fixed Auto Fill Int and Int HV behavior at higher decimation rates

<br/>


## Version 1.94.0 (2026-10-04)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1940.zip)
CRC-32: `D5C2F930`  
SHA-256: `0fff11ea27a0c8a5e0c8ec42696d761dc4311855915ad5716aad64b6a6508ab0`

### Changelog:
- Further cleanup of the VRR controls
- In the HDMI menu, "VRR" is now called "VRR Format" and selects which type of VRR signal, if any, is sent to the display (Off, FreeSync or VESA)
- Sync Lock now has a "VRR" mode, after "Triple Buffer". When the display supports the selected VRR Format it starts True VRR frame locking with the source; otherwise it acts like Adaptive Triple Buffer and the Sync Lock line shows why
- The other Sync Lock modes send the VRR infoframe to instruct the TV but do not alter the length of the frames
- Want the old behavior (VRR injection only)? Set VRR Format to FreeSync or VESA and pick the Sync Lock method you were using before (i.e., Gen Lock)
- Want True VRR? Set Sync Lock to VRR and set VRR Format to the type your display supports (FreeSync or VESA)
- As before, VRR implementations vary widely in quality and robustness between manufacturers and models. Some displays require several settings to be changed before VRR works, and switches and AV receivers in the chain may also block VRR. Please utilize the support resources provided by your display manufacturer as needed.

<br/>


## Version 1.93.2 (2026-10-03)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1932.zip)
CRC-32: `5E8D3899`  
SHA-256: `7ec1b081b38f96da4cdfb5d561c5741466b1b0073cb83de5508022bb0d1aa4ca`

### Changelog:
- Fixed issue where the ALLM bit was not being transmitted
- Increased blanking period during VRR enable to try and force badly implemented TVs to resync to the new VRR stream
- At this point, VRR appears to work on the majority of setups but due to the many variations in switches, TV, TV settings and firmware YMMV

<br/>


## Version 1.93.1 (2026-10-02)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1931.zip)
CRC-32: `9B8A6E05`  
SHA-256: `fabbb79da7a0f21c5f55917a3354bc914465be3e539c287e81f3dfc73cfd2c22`

### Changelog:
- Further cleanup of true VRR generation
- ALLM automatically enabled when the display reports support

<br/>


## Version 1.93.0 (2026-10-02)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1930.zip)
CRC-32: `8B7457F0`  
SHA-256: `95d0b3effc69931518d85f9c1488235469e3625f75d41d388351c75115a7e66b`

### Changelog:
- Improved VRR compatibility
- True VRR now works with BFI (same as Gen Lock)

<br/>


## Version 1.92.0 (2026-09-30)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1920.zip)
CRC-32: `C73216E7`  
SHA-256: `89667ec5c7941aca86cd6c261fd03adb544e84ebdf7153878fc4d4ddf860ff90`

### Changelog:
- True VRR capability added, the best of all worlds for supported displays: minimal lag, glitch-free resolution changes and a perfectly stable clock
- Better than Gen Lock: the pixel clock stays completely stable, so the momentary blip in video or audio on some less tolerant displays is completely avoided with true VRR
- True VRR available for all models: RT4K Pro, RT4K CE and RT6X CE
- To enable, go to the HDMI Output menu and select FreeSync or VESA
- Automatic fallback for non-VRR displays: the mode stays injection only
- Currently does not support BFI: a significant rework of the BFI engine is required
- Minor remote control optimizations

<br/>


## Version 1.91.0 (2026-09-29)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1910.zip)
CRC-32: `3531B5F7`  
SHA-256: `4578df82ee9ad165be2347e9f7f67700ad7dfd622207eae116e60848c0bfd179`

### Changelog:
- Rotation now supports 480i and 576i sources (RT4K Pro)

<br/>


## Version 1.90.1 (2026-09-29)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1901.zip)
CRC-32: `3ABB8190`  
SHA-256: `dab960404c64382daa3ef069f66ad8e949c21c7cad8b367dc143eeb355dffbd9`

### Changelog:
- Sparse-lattice coherence voting for sample rate detection (i.e. faster response to game resolution changes during dim/cut/fades)
- Further improvement in the sample rate detection engine combined with 1.90.0 and 1.89.0

<br/>


## Version 1.90.0 (2026-09-28)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1900.zip)
CRC-32: `4286F284`  
SHA-256: `ee918b6e6fea30f952675e50a5ac3c39ca2484edf143c81880478312c74743de`

### Changelog:
- Adaptive cancellation of secondary artifacts for auto decimation and phase detection
- Combined with the 1.89.0 harmonic nulling, this should result in reliable sample rate detection even under ambiguous and poor signal conditions

<br/>


## Version 1.89.0 (2026-09-28)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1890.zip)
CRC-32: `642D61D4`  
SHA-256: `ebb8969600d4ce945540d18871e817ab43298560fdcbe3ceff8c1056877204a7`

### Changelog:
- Wavelet-domain edge discrimination with harmonic nulling for decimation and phase detection

<br/>


## Version 1.88.0 (2026-09-27)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1880.zip)
CRC-32: `31A1B22A`  
SHA-256: `b8ec458b949522c5a62236ed5519f046cb5c66f9e02fdbdda7d31f7de385693b`

### Changelog:
- Rotate can now accept up to 1280x720p input sources
- Fixed RT6X issue where 1920x1080p may glitch when used in Gen Lock + a buffer delay of a full frame
- DRAM controller optimizations to clean up glitches that may have been encountered on edge cases / rarely used non-standard resolutions
- Further cleanup of edge cases that caused edge garbage pixels on the left and right sides for rarely used sample rates / input sizes
- Slightly faster Enhanced S-Video chroma alignment lock when pathological conditions are encountered

<br/>


## Version 1.87.4 (2026-09-26)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1874.zip)
CRC-32: `0F1969CA`  
SHA-256: `ac42b66884b88cb9fc1c944f7fd575bfe3f3e4a0e23e8a6ac272c9e45737430f`

### Changelog:
- Further SDP alignment optimizations
- Renamed N64 mode to N64 Auto Deblur to indicate detection of interpolated output and reconstruction of the original 320-wide source

<br/>


## Version 1.87.3 (2026-09-25)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1873.zip)
CRC-32: `6DCE6294`  
SHA-256: `b90be0e654322d6f41119827ff5c3ed6d1493c2565bb3484753158d406400a21`

### Changelog:
- Third-generation LumaCode engine
- Replace the lumacode folder on your SD card with the one in this zip
- Start from the default profile, set LumaCode Enable to On (AGC), and adjust Word Trim only if needed
- The revised AGC and automatic word alignment should make further adjustment unnecessary
- All systems recalibrated against the reference implementation

<br/>


## Version 1.87.2 (2026-09-24)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1872.zip)
CRC-32: `15D705CA`  
SHA-256: `58e5ceef02fbf4bfd262ec7e48f5bf0154cf48ff7ba0ce557d2bc3e8f5df8559`

### Changelog:
- Further Enhanced S-Video reliability improvements

<br/>


## Version 1.87.1 (2026-09-23)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1871.zip)
CRC-32: `F33C0970`  
SHA-256: `85f859e4e1098117ece81621d48dc88e3c2d605fff535163439022693ddf10d5`

### Changelog:
- Further refinement of the Enhanced S-Video, N64 and automatic alignment algorithms

<br/>


## Version 1.87.0 (2026-09-22)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1870.zip)
CRC-32: `3B627800`  
SHA-256: `f17197366df5e1ed0140db60a0b28086c2fef214f673dad28be63871e26533f5`

### Changelog:
- Second-generation Enhanced S-Video engine
- Vastly improved automatic luma and chroma alignment across all sample rates
- Set Trim to 0 (it should not be needed)
- Enhanced S-Video now supports very high sample rate PAL sources

<br/>


## Version 1.86.0 (2026-09-22)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1860.zip)
CRC-32: `61A444D9`  
SHA-256: `feb55cf3c7082223e94ccd12d1948883671621c6c293fea1e0780bc27c1cdcf8`

### Changelog:
- Added N64 mode (Sample Rate menu, Detection Mode = N64): locks the sample rate for the N64 and automatically detects when deblur can be applied
- Fixed horizontal dynamic calibration alignment against the selected phase index
- Fixed Saturn 320 and 352 scaling settings colliding (previously tuned Saturn settings may need a one-time re-tune)
- HDMI output driver optimizations
- All three bitstreams rebuilt: rt4k_1860, rt4kce_1860, rt6x_1860 -- copy ALL rbf files to your SD card together with this firmware (it only loads the *_1860 bitstreams)

<br/>


## Version 1.85.0 (2026-09-21)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1850.zip)
CRC-32: `D23B038C`  
SHA-256: `af877da5e9ffb8f0ac825e4976a296b448e1bdc48cbec4be138bff0d737ba427`

### Changelog:
- Internal optimization of math rounding

<br/>


## Version 1.84.0 (2026-09-20)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1840.zip)
CRC-32: `127C3B64`  
SHA-256: `becc41e81d9423517644349dc93231314efd04e51a54b288dfb54a4d12c4078f`

### Changelog:
- All-new third-generation auto decimation and auto phase engine
- Far more reliable decimation factor detection
- Sharper phase detection
- No more hunting between multiple valid phases
- Applies to all 4K and 6X models

<br/>


## Version 1.82.1 (2026-09-18)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1821.zip)
CRC-32: `D953ED66`  
SHA-256: `006cb18908685c54fdccc9770221ce5aa4269ee450eac1558ccff11f5df20cfd`

### Changelog:
- Further re-write of the HDMI transmitter drive
- Second generation lumacode decoder engine implemented
- Improved automatic symbol learning and calibration
- Try leaving it in the defaults settings: On (AGC), auto decimation phase, auto word phase
- Zip file contains updated lumacode .lmc files fixing errors including the NES blacker than black entry and default word alignments for each system

<br/>



## Version 1.80.1 (2026-09-12)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1801.zip)
CRC-32: `C748447C`  
SHA-256: `06eda61c71c57cec82c48f1709e056be4a8725a3d5d4a6b3b3d69fbea88d6118`

### Changelog:
- Fixed screw-up with banner image alignment on the last RT6XCE FPGA build

<br/>



## Version 1.80.0 (2026-09-11)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1800.zip)
CRC-32: `2851F5E2`  
SHA-256: `aa2d5f0ea7dd6efedeffdee959b990a0eb9360fc5dc8b91a06443a86f12c3e58`

### Changelog:
- Recalibrated RT6XCE SDRAM controller eliminating glitch on a small subset of units
- RT6XCE SDRAM controller now uses gearbox
- Overall stability improvements in HDMI output transmitter and self-healing, especially at lower resolutions
- Fixed excessive dwell time on querying HDMI transmitter status
- (Related to above) solved data transmission errors when flow control is not used due to stall
- Increased serial TX / RX buffer such that the ACK mode is safe by construction across all baud rates
- Added CRC16 only ACK mode to avoid SHA256 penalty per block
- Added ability to transfer the video input measurement struct across the serial link
- Fixed VGA detection rules for DOS 400p and 1600x1200

<br/>



## Version 1.77.0 (2026-08-28)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1770.zip)
CRC-32: `D17B6712`  
SHA-256: `79dd79826c9013a0b7d3c6c4b3496a4aecf218850e63bbffa6823c7b7fafa488`

### Changelog:
- Deployed RT6X FPGA images / Compatible with RT6X
- Improved compatibility with legacy SD / MMC cards
- Fixed off by 1 pixel alignment issue with the upgraded banner

<br/>



## Version 1.75.0 (2026-08-16)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1750.zip)
CRC-32: `9CD45542`  
SHA-256: `b46a93411843f4d6f50aacfa15db36697a53057fdf5cb1cd17ea067b095e6fb5`

### Changelog:
- Default USB-Serial baud rate now 2,000,000 instead of 115,200
- Implemented significantly expanded serial control interface on both USB and HD15 ports (example software and documentation pending)
- Banner now operates on an 8-bit palette: 24-bit BMPs are palletized automatically while 8-bit BMPs are directly loaded with the embedded palette
- Improved banner image quality, while using less FPGA BRAM resources, allowing RT4KCE to have the same quality as the Pro model
- Banner now automatically color corrected when HDR is activated

<br/>





## Version 1.72.0 (2026-08-07)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1720.zip)
CRC-32: `41839944`  
SHA-256: `e9787d60e92f84a20c7fe9a5b5612ab5855f1525cae8d4ee8e010532313ca55f`

### Changelog:
- Improved speed of the SMPTE 2084 calculation and LUT upload making the menu more repsonsive
- Fixed the issue that broke vertical decimiation beyond factor 4
- Added 640 mode to Saturn Detection

<br/>


## Version 1.71.0 (2026-08-02)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1710.zip)
CRC-32: `5D99E5AC`  
SHA-256: `f26770444abe00ee5f45a9c666ec3cbec5d51eabaed2b96e19a8bff0d9695c42`

### Changelog:
- Further ALM recovery.
- Fixed misroute which prevented 192 kHz audio from HDMI sources from working.

<br/>



## Version 1.67.1b (2026-08-01)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1671.zip)
CRC-32: `9921AF38`  
SHA-256: `fe90fe271c343aa3e000c3bf41eb39aa621d9c3265ff8a3b5b504df632077f19`

### Changelog:
- Fixed uptime counter bug where very long uptimes interfere with the SD card timeout.
- Fixed DV1 auto load from 1.67.0.
- Fixed glitch that caused stale IIR filter settings during mode changes.
- Main loop timing cleanup.

<br/>




## Version 1.67.0 (2026-07-31)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1670.zip)
CRC-32: `70C5AC9B`  
SHA-256: `ba9335fd3e98e2ec41941751fd6d868c6dfeaf69b41ac4b7ef22aeccea9b08cb`

### Changelog:
- NTSC-50 fully enabled by going to the SDP menu and forcing the mode manually.
- Massive FPGA side infernal optimizations to reclaim ALMs for future use.

<br/>



## Version 1.65.1 (2026-07-28)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1651.zip)
CRC-32: `3E5CC34D`  
SHA-256: `62b6aadbd6b8b1953f352d9c1bf041222cca70d708ceedad1c7d34a2c4b01339`

### Changelog:
- Cleaned up HDMI Transmit side audio configuration settings.
- Improved audio resampler lock speed.
- VU meter now works and can monitor the levels coming out of the resampler.
- More massive infernal optimizations, MCU side FW now uses less RAM and Flash than launch day.

<br/>



## Version 1.64.1 (2026-07-26)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1641.zip)
CRC-32: `AFA20EE4`  
SHA-256: `d090f0898ecba75aff03a5ecc9f7963b3524a2d001117f95990f625aa1c3ee6d`

### Changelog:
- Clean compile after cleaning some lingering issues in the timing constraints.
- Fixed I2S alignment issue when the audio resampler is used with HDMI inputs.

<br/>



## Version 1.63.0 (2026-07-25)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1630c.zip)
CRC-32: `48D69071`  
SHA-256: `0479036bf15cb01b1700c4cd427206288c3567f536c2e68886ccc926c5a3b354`

### Changelog:
- Fixed interpolation kernel miscalculation in RoTATE mode.
- Added ASRC audio re-sampler for HDMI (stereo only) and TOSLINK inputs.
- Audio re-sampler is capable to taking off spec modes such as the SNES 32 kHz or the Gamecube 44.042 kHz and outputting a standard 48 kHz or 96 kHz.
- Found in the audio menu. RT4K Pro only. 

<br/>


## Version 1.62.0 (2026-07-24)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1620.zip)
CRC-32: `1E1E0C2B`  
SHA-256: `21386f29c74585f38b4d0f6e2d7683b8b74d663bb72fb21855746c349ebb69b7`

### Changelog:
- Implementation of tiled framebuffer for Rotation mode.
- Implementation of quad banked interleaved DRAM acccess.
- Max allowed input resolution for rotatable images is approx. 720x480p or 800x600. Interlaced inputs not yet supported.
- Note: the cop for disabling illegal sized inputs is not fully implemented. For example if you try to rotate 1440x480p, you may see glitches. If you are rotating 480p sources, make sure the decimation is set so that the active input size is 720x480.

<br/>



## Version 1.59.0 (2026-07-16)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1590.zip)
CRC-32: `E7D5EB66`  
SHA-256: `5569148dddd0c5d6d59b50dffcedff0a6df54e86e4f52e84676a6458fca1029e`

### Changelog:
- On screen keyboard for entering profile file name on save.
- If a current profile is loaded, a new save will be placed in the current folder instead of root.
- Further massive infernal optimizations.

<br/>


## Version 1.56.0 (2026-07-14)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1560.zip)
CRC-32: `03CDB9F7`  
SHA-256: `9fbbf43bdb15e4f906a04056b538405725f22a5a7f592d4469f12968e9e974a7`

### Changelog:
- File selection UI now has small arrows on the left hand side indicating more files off page in their respective directions.
- Scrolling happens now in the middle of the page, before hitting the very end, so you can see files before and after the current selection.
- DRAM controller carefully re-calibrated to improve upon the settings found in 2022.
- Further infernal optimizations.

<br/>



## Version 1.53.0 (2026-07-10)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1530.zip)
CRC-32: `70C8F993`  
SHA-256: `771b225f6f614822544aed8a428eaa893906a2f4b36ff525239eeff4479367d8`

### Changelog:
- RT4KCE now supports continuous auto decimation phase.
- De-blur 8/4 removed from the Sample Rate Detection: experimental feature that was not reliable in the field to clawback resources.
- Lumacode Enable is now: Off/On (AGC)/On (Manual). On (AGC) automatically analyzes the distribution of codes and calibrates slicer thresholds accordingly in real time. You can leave the ADC gain in its defaault position.
- Internal optimization and timing cleanup.

<br/>

## Version 1.51.0 (2026-07-07)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1510.zip)
CRC-32: `F8114246`  
SHA-256: `bfa1c7ef90b80d50506093c8d4c68f8efebc234a8098cc0cf8e73a57f437f0f9`

### Changelog:
- First attempt at LumaCode support. Both Pro and CE models are supported.
- Enable LumaCode in the Sample Rate Detection -> LumaCode -> Enable.
- Select a system preset. You will need to copy the lumacode directory over to the SD card.
- Currently only the NES presets have been tested.
- Preset file format first line dictates the sample rate, decimation factor and palette (LumaCode pixels/word implict in the number of palette entries).
- Sample rate/decimation = LumaCode symbol rate. Higher decimation factors give more room for the auto phase.
- Run auto-gain. If needed adjust ADC pre-gain further to tweak the slicer thresholds.
- Limitations: only NES tested so far. GTIAdigitizer (Atari 8bit) 12-bit/pixel is not supported.
- More internal optimizations to clawback resources.
- As always, testing of these experimental builds is greating appreciated because they contain both new features and under the hood optimizations that don't offer anything new, but clear resources for future development.

<br/>


## Version 1.48.0 (2026-07-04)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1480b.zip)
CRC-32: `2DC11FA2`  
SHA-256: `dbd4274b2f9fec14f50af967d075637c8290eb24ee1cd96c3eba43fcd33be089`

### Changelog:
- The Horizontal Blur filter engine has been rewritten from the ground up [RT4K Pro Only]. The old first-order filter is now a true second-order design, which enables a whole family of new filter types with no change in processing latency.
- The original two modes are still there, renamed to reflect what they actually are: "IIR LPF" is now "RC Lowpass" and "IIR HPF" is now "RC Peaking". They behave the same as before and existing profiles carry over automatically.
- Three new lowpass types, in order of steepness: Gaussian (zero ringing by construction, the gentlest), Butterworth (maximally flat), and Elliptic (the sharpest cutoff).
- Three new notch types: Notch, Notch Wide, and Notch + Low. Instead of rolling off everything above the cutoff, these remove a narrow frequency band and leave the rest of the picture alone.
- Notch filters are aimed at cancelling dither patterns at their exact frequency. For example, Notch + Low at 3.35 MHz is well suited for cancelling Genesis/Mega Drive dithering -- the "+ Low" variant also gently shelves everything above the notch to mop up the leftover high-frequency residue.
- The filter frequency control now adjusts in 0.05 MHz steps for much finer tuning. Existing profile values are migrated automatically.
- Corrected the filter frequency calibration on the composite/S-video decoder path (it was previously off by a factor of 2).
- Fixed two long-standing bugs in the edge detection of the motion adaptive deinterlacer. Diagonal edges should now resolve more consistently.
- Internal optimizations.

<br/>

## Version 1.44.0 (2026-06-29)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1440.zip)
CRC-32: `55AFCDC4`  
SHA-256: `71854f25d001e8e77b99264c940d484e425ae368097827110a1a1efb3b5abd91`

### Changelog:
- Fixed bug introduced a few versions ago where horizontal scaling changes were no long smooth.
- AUX4 now resets input crops to their base position (thank you cobhc for the idea).
- Fixed edge case handling of custom modelines from the sd card. Keep Cur. Res. only works for slots 1/2 (the universal ones) since otherwise it would overwrite the profile's existing data.
- Added "Native Sampling" to Video ADC menu. For applicable modes (Auto Fill, Proportional, Auto Fill Int/+ and where a know PAR is present or Free Form), the ADC sample rate will automatically track such that no horizontal scaling is needed.
- Note: the ADC has a maximum sample rate of 4095 and that CE models have a maximum input width of ~2048, so at 4K resolutions, this feature works only on the Pro model. For out of bound values, the ADC sample rate is set to the maximum and the horizontal scaler is used.

<br/>


## Version 1.42.0 (2026-06-27)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1420b.zip)
CRC-32: `FD153E62`  
SHA-256: `ab5772baef45420690f0667273cca3296e8b9cecc8d2cc072b3fb367841104db`

### Changelog:
- EDTV Sample Rate Detection is now Off/On/On+VGA.
- On+VGA applies the CEA-861 timing when 480p type signals are detected on RGBHV (useful for Dreamcast).
- Sample Rate Detection adds Link Scaler/Vert.
- Turning Link Scaler/Vert. means that all decimation factors use the same base scaling mode and vertical scaling factor.
- Useful if you only want to define the horizontal settings for each decimation factor but want the vertical settings to be universal.

<br/>


## Version 1.40.0 (2026-06-25)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1400.zip)
CRC-32: `FA82B0B2`  
SHA-256: `e3ca75c3974fc950bdaa9b0807db6b96e1095c431f9c4474624a52197e0c0f4c`

### Changelog:
- Internal optimizations

<br/>


## Version 1.37.0 (2026-06-23)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1370.zip)
CRC-32: `2C7CB7A4`  
SHA-256: `eeef4ffa79217da94f4139af34e680fc27f9c74870192978ed70ec356d237595`

### Changelog:
- Smooth I/P no longer incurs a vertical sharpness loss when Bilinear Sharp is used and the underlying source image is progressive.
- Folder notes (_info.txt) ncan now take up nearly the entire height of the OSD.
- Reworked the scaler mode help/tips thanks to Mr. Moro.


<br/>




## Version 1.31.0 (2026-06-17)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1310.zip)
CRC-32: `527697DC`  
SHA-256: `120b525dd83a3186014a7a44f33578f6cbc48adbc059a6b21650b0477b3640fc`

### Changelog:
- "Simple" and "Regular" mode now unified.
- "Simple mode" replaces page 1 of the "Regular" menu.
- As before, profiles loaded via Browse Starter Packs retains the current input and resolution until it is saved on the same unit.
- Accordingly, the HDMI output link goes to the full HDMI menu and the Profiles link goes to the full profile management menu.
- AUX 8 remains a quick shortcut to the Advanced Settings page.
- EDTV mode added to the "Sample Rate Detection" menu. Enabling EDTV mode sets the sample rate to 3432 (480p) and 3456 (576p) with a decimation factor of 4 with auto phase possible (Pro models)
- Folders may optionally contain an "_info.txt". If present, the contents will be rendered at the bottom of the file selection menu.


<br/>




## Version 1.28.0 (2026-06-15)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1280.zip)
CRC-32: `80F341DE`  
SHA-256: `8e8b4066c597b8db4aaa9794bb8c78c6f6c992bade6cc5b54b640679816f8519`

### Changelog:
- Adaptive Triple Buffer is now the default mode.
- Adaptive Triple Buffer now also selects the true 50 Hz or 60 Hz CEA-861 variant rather than simply adjusting the clock.
- This should eliminate edge cases where some TVs reject for example, 4K60 CEA-861 timings but clocked at 50 Hz.
- Automatic timing switching also applied to Gen Lock and Frame Lock modes.
- Buffering menu reordered: Adaptive Triple Buffer (default), Gen Lock, Frame Lock, TBC, Triple Buffer (last). Existing profiles migrate automatically.
- AUX 8 button is now mapped to pull up the Regular menu if in Simple Mode and vice versa. This allows users quick access to the alternate system without switching modes.
- Fixed loading custom IR remote code sets (ir_remote.txt) from the SD card, including remotes that use higher address codes.
- Vertical Pan readout now shows the scale factor (e.g. 6x).

<br/>





## Version 1.27.0 (2026-06-12)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1270.zip)
CRC-32: `0ABFCCD6`  
SHA-256: `22b499006d40a96dcaa70ce9dfd8b3036b51ef279e513c0ef33cf6de0668f3ca`

### Changelog:
- Fixed edge case in Int+ and Int HV+ mode where if the factor is already a perfect integer, the scaling does not jump up to the next highest integer factor.
- New "Vertical Pan" control for the Auto Fill Int+ and Auto Fill Int HV+ scaling modes. Slides the picture up or down within the vertical overscan to help optimize the viewable portion without having to go through the more complex process of manually trimming both the top and bottom crop controls.
- New "Simple Mode" (Beta): a streamlined, single-page menu with the basics (input source, output resolution, profiles, and basic picture controls) plus a short on-screen tip for whatever item is highlighted. Turn it on under OSD/Firmware by selecting "Switch to Simple Mode", and use "Switch to Regular Mode" to leave. Your choice is remembered across power cycles.
- Simple Mode is an opt-in beta we're putting out for feedback. Please report anything confusing or unclear, especially the on-screen tips and the way profiles load and save.
- "Browse Starter Packs" loads ready-made profiles from the /profile/_starter folder on the SD card. Currently this folder is mostly empty with a few new CRT profiles for fun and some example console profiles. If this feature rolls out permanently, we will need to curate it.
- In Simple Mode, loading a profile that wasn't saved on this unit (for example a Starter Pack, or a profile made on another device) keeps your current input and output resolution and only applies the picture settings, so a Starter Pack won't unexpectedly change your input or screen resolution.
- In Simple Mode, once you save a profile on this exact unit, loading it afterward also restores its saved input source and output resolution.

<br/>



## Version 1.24.0 (2026-06-09)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1240.zip)
CRC-32: `AF7943B1`  
SHA-256: `e5d677fb0e62e1371046322bc4397370422cb369d44f4003c216d4ab24fd5994`

### Changelog:
- New "Keep Cur. Input" and "Keep Cur. Res" options in the Load Profile menu. When you manually load a profile, these let you stay on your current input and/or resolution instead of switching to whatever the profile was saved with.
- "Keep Cur. Res" has "Off", "On" and "On + Auto Scale".
- "On + Auto Scale" analyzes the scaling mode and settings in the profiles and resizes the picture proportionally to intelligently translate the scaling settings from the profile's output resolution to the current output resolution.
- These two settings are profile invariant (globally applied not locked to a profile).
- These two settings do NOT apply to profiles autoloaded for SVS or DV1 (for obvious reasons).

<br/>



## Version 1.23.0 (2026-06-08)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1230.zip)
CRC-32: `4FDBFCDE`  
SHA-256: `2a1ec85b1462e4b0fc350f75a28a98960e507079673a4c9ac08b17c29e3eedd5`

### Changelog:
- Fixed custom modeline loading glitch that caused the incorrect paramters to be loaded when the same slot is used twice in a row
- Cleaned up BFI menu: Blur is no longer adjustable in MPRT and CRT Sim modes since Blur is not applicable
- Cleaned up BFI pattern visualization for MPRT and CRT Sim modes
- Added new scaling modes: Auto Fill Int+, Auto Fill Int HV, Auto Fill Int HV+ (useful for console optimal sampling modes)
--Auto Fill Int+ rounds the vertical factor: similar to 1080pOver on the 5X
--Auto Fill Int HV is takes the Auto Fill Int result, calculates the horizontal based on the PAR, and rounds the Horizontal to the nearest integer value
--Auto Fill Int HV+ is the same idea but overscans the vertical factor
--Useful to acheive ultra sharp pixels while attempting to maintain a reasonable final AR approximation


<br/>



## Version 1.21.0 (2026-06-05)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1210.zip)
CRC-32: `CA5B15CC`  
SHA-256: `eef625d6e756375d336dbb9d9c3a30069f168e5cb0be8757bc80ee9829581423`

### Changelog:
- Modeline slots 3/4 are now user definable by loading a file from the /modelines folder
- 3/4 opens a file dialog box after which the selectede modeline is immediately loaded
- Once loaded, it can also be recalled with custom resolution 3/4 button on the remote
- If nothing is specified, 3/4 loads custom3/4.txt as before
- 3/4 are saved on a per profile basis
- BFI menu now displays the exact BFI pattern to help visualize blur/strobe


<br/>



## Version 1.17.0 (2026-05-31)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1170.zip)
CRC-32: `B4258D24`  
SHA-256: `0fb32a35ad03d4a92f219b6c07497dfef9fc27313c0254053c0e9aa20aed19c3`

### Changelog:
- Implementation of hardware abstraction layer
- More (extensive) internal clean up
- No new features (yet)
- Consider 1.10.0 as the stable in the interim

<br/>



## Version 1.10.0 (2026-05-26)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1100b.zip)
CRC-32: `D6EB7FB0`  
SHA-256: `7d0ab781f7bb06ff59477686d2309d45dfb692ee796acc228e6ec5fc7461357a`

### Changelog:
- Fixed deep buried logic error that prevented CRT simulation (alternating scanlines) deinterlacing from working in 120 Hz / 240 Hz / etc
- Internal clean up
- Reset the version count system

<br/>



## Version 1.9.9.9.9 (2026-05-06)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_19999.zip)
CRC-32: `DDB344D5`  
SHA-256: `15936424b290da8ff916554acfcefca26cf95dc4fd12175cad58d10b0adf24cd`

### Changelog:
- Rolled back VESA freesync to old format. Thanks to everyone in the Tink discord who helped test.

<br/>


## Version 1.9.9.A (2026-05-04)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_199A.zip)
CRC-32: `24C7FF00`  
SHA-256: `57155fced6fc19879683d009b4f5ede5ea36a034d0365e70b91087bf0e5bbc08`

### Changelog:
- Changed VRR infoframe write [thanks kimbabpslice]
- Fixed pseudo-interlace breakage which happened somewhere when the scaler was re-written to accommodate e-conserve scanlines

<br/>


## Version 1.9.9.9 (2026-04-29)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1999.zip)
CRC-32: `EA38A114`  
SHA-256: `37cd5c7857ee32a24d8236f418a74258a14a49afcb8c6e2be94251e04cae7577`

### Changelog:
- Internal optimizations / bug fixes
- Adjusted RAM read/write size calculations further for analog video sources
- Stable candidate incorporating all the changes since 1.9.6

<br/>


## Version 1.9.9.8 (2026-02-14)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1998ffs.zip)
CRC-32: `D5014541`  
SHA-256: `a3fe3e0d73f3789c166a84e0b399231bead5d621462812ad5c7448853f1412a5`

### Changelog:
- Modified analog video PLL calculations to minimize 480p instabilities
- Modified DRAM page size calculation to fix the edge glitch in some analog modes where the active image area exceeds the pre-defined active range
- Added the ability to apply the "3D comb" to HDMI input sources for watching DVDs that used composite masters and have embedded composite artifacts
- Internal changes in the HDMI 2.0 initialization settings
- Added a high-pass filter (similar to the pre-emph in the RT5X)
--Horizontal Blur now has a IIR HPF in addition to the IIR LPF
--The frequency setting controls the frequency at which the HPF starts to boost the signal
--Added by request of Chungo

<br/>


## Version 1.9.9.7 (2025-12-30)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1997.zip)
CRC-32: `25E41F4C`  
SHA-256: `63c09f6474db3331368ebe913cedc9c2092ee4009416e927d1759139a125c767`

### Changelog:
- Removed the 'Red Bleed' function (which was always marginal)
- Replaced with 'Normalize Energy'
- Applies Energy Conservation to the standard scanline system
- Best of both worlds: standard scanlines are better at fractional scales, have softer edges/superior blending
- 'Normalize Energy' restores the brightness lost/gamma shift/black crush once 'Intensity Modulation' is applied
- Need to be in linear light (input gamma = 2.2 to 2.4, output gamma = 2.2 to 2.4)
- Works in HDR

<br/>




## Version 1.9.9.6 (2025-12-15)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1996.zip)
CRC-32: `FBE95928`  
SHA-256: `02c8ed818ce793b6fa6eb7165fc22bb4b41fb7e5018944d3c78dc01df2f3e5fc`

### Changelog:
- Added Spatial Redistribution Masks (credit to Tim Lottes for the algorithm)
- Mask enable now has 'Multiply' (previous algoirthm) and the new 'Spatial Redistribution' which minimizes brightness loss
- Same mask format (BMP_ as before with a few restrictions
- The same color cannot be on at both the left and right edge of the mask
- The same color cannot be on more than two pixels in a row
- Any value >0 will be interpreted as 'On' while a value of 0 is 'off'
- Alpha mask is not applicable for Spatial Redistribution
- Invalid masks will be automatically detected and the 'Multiply' algorithm applied instead
- Spatial Redistribution works best for dense Aperture Grille type masks
- Adjusted Energy Conservation beam spread algorithm to make it more effective
- Tweaked 240p/288p/480i/576i sync thresholds
- Tweaked Wide Tolerance field detection
- Fixed inverted logic for auto DV1 RoTATE
- Includes a few example profiles combining Energy Conservation scanlines and Spatial Redistribution Masks

<br/>


## Version 1.9.9.5 (2025-12-01)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1995.zip)
CRC-32: `03992353`  
SHA-256: `6f6101668fa0d6c203cfdc2da66ff57ac27c65b436b855f211e12a7e5340d23b`

### Changelog:
- Added Energy Conservation Scanlines (credit to Tim Lottes for the algorithm)
- Energy Conservation allows for scanline effects WITHOUT losing (much) brightness or shifting the gamma curve unlike standard methods
- Bright enough to use in SDR, without relying on HDR modes, which not all displays support or support accurately
- For analog sources, be sure to properly calibrate the gain first, otherwise scanline will be too thin
- Energy Conservation Scanline generation works seperately from the Vertical Interpolator
- Use the Vertical Interpolator can be used to further shape the response (suggested Cubic or Biliner Soft)
- Processing pipeline MUST be operating in linear light mode (input gamma = 2.2/2.4, output gamma = 2.2/2.4)
- Example profiles included for energy conservation as well as use with MPRT in a 3840 x 1080p modeline (see below)
- Added support to automatically for non-square output pixels such as 3840 x 1080p
- Example Modeline: "3840, 176, 88, 560, 1, 1080, 4, 5, 45, 1, 120, "3840x1080p120", 0, 2.0"
- New parameter at the end "2.0" tells the scaler to stretch by 2x in the horizontal
- Added support for auto-rotation in MiSTer DV1 (untested)
- Possibly fixed a bug with incorrect frame being latched in some BFI modes causing a skip as the genlock converges

<br/>



## Version 1.9.9.4 (2025-11-15)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1994.zip)
CRC-32: `08460144`  
SHA-256: `a536f2093be5235beec75591dd56d71a6a85fc481a8cff10d2cf4d0d31ffb692`

### Changelog:
- Variable MPRT Black Frame Insertion added to the RT4KCE

<br/>

## Version 1.9.9.3 (2025-11-12)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1993.zip)
CRC-32: `2BF01028`  
SHA-256: `57489ab3fe33c2d23bae09de3cc02b96f975812885c1b4d862c101faf968b673`

### Changelog:
- Added "Variable MPRT" to the BFI modes [RT4K Pro Only] credit to Timothy Lottes for the algorithm and Blur Busters for his advice
- Reduces loss of brightness while still maintaining motion clarity compared to standard BFI modes
- Similar overall effect to CRT phospher decay
- Use the gain control to adjust the overall brightness
- Need to be in linear light mode (e.g., input/output gamma = 2.2)
- Fixed bug that programmed the wrong CSC for the front S-video port

<br/>



## Version 1.9.9.2 (2025-11-08)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1992.zip)
CRC-32: `56EB2A4D`  
SHA-256: `8c03c844651790184ad1bf5eecf56ae60c7e9f21360279098649bd8e2494c35d`

### Changelog:
- Added real time clipping indicators when adjusting ADC offset, gain and SDP contrast, brightness
- Red indicates pixel is at maximum value, blue indicates pixel is at minimum value
- Threshold is 0 to 255 for analog RGB/YPbPr
- Threshold is 16 to 235 for decoder

<br/>

## Version 1.9.9.1 (2025-10-27)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_1991.zip)
CRC-32: `C26A721A`  
SHA-256: `71833408930131e96fdc60d54b94adc8309bcb90e2a7d462a841bcb6148a65bb`

### Changelog:
- (re) Fixed 1024 x 768 but off in RT4KCE
- Enabled AUD and COL buttons on RT4KCE
- RT4KCE confirmed uses the same multi-field motion detection for Motion Adaptive Deinterlace as RT4KPRO
- Migration to Quartus 24.1 toolchain and IP blocks
- Clean up and re-work of edge adaptive interpoaltion code that caused timing congestion

<br/>


## Version 1.9.9 (2025-09-14)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_199.zip)
CRC-32: `943EFA43`  
SHA-256: `f0503a7e646994cd50cbab5b90c92603d0ed170f1d2f967ddc9222822c163418`

### Changelog:
- Increased the headroom for the SDP expanded gamut due to feedback about how high the illegal RGB codes can get from sources like the NES
- Set the default SDP contrast (gain) to -20 (old) to 0 (new), old profiles are automatically adjusted upon loading
- SD card removal exits the file load menu and causes the directory to be re-read to avoid stale data

<br/>


## Version 1.9.8 (2025-09-06)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_198.zip)
CRC-32: `BDEDEA0E`  
SHA-256: `8ef21766c10c0299b66969110dd36f46552b13514267b738c898b45c165ca195`

### Changelog:
- Reworked the expanded gamut pipeline due to some math errors and reduce resource usage
- Linear light (e.g., input gamma = 2.2/2.4) or HDR pipeline must be enabled for this to work
- Check SMB1 sky or NES Kirby sky (and other blue-ish tones)
- Biggest difference found thus far is allowing the blue channel to be overddriven as a result of NES illegal colors
- Pale purple/blue from clipped illegal colors -> intense blue (with slight purple cast)
- Three example profiles are included
- Still considered highly experimental until further notice

<br/>

## Version 1.9.7 (2025-09-04)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_197.zip)
CRC-32: `39D7B736`  
SHA-256: `25cf947b90e30ba1d44f3c4155dc1efd99c9efc4f6dfc277a4e8911fe9965c56`

### Changelog:
- WARNING: HIGHLY EXPERIMENTAL BUILD, PLEASE USE 1.9.6 UNLESS YOU WANT TO TRY THE EXPANDED GAMUT
- Modified auto-gain analyze post-decimation data rather than pre-decimation data to avoid false detecting on artifacts
- Added NTSC-50 support (untested)
- Added the ability to decode SDP signals into an expanded Rec. 2020 gamut to preserve "illegal" colors from invalid YCbCr values (e.g., blue-purple sky in SMB1)
- Recoded Rec. 709 RGB values less than 0 and greater than 255 are preserved and converted to Rec. 2020
- Mimics the behavior of a purely analog decoder/CRT where the electron guns can be overdriven
- A linear light pipeline (e.g., input gamma = 2.2) MUST be used for this to work properly
- Two example profiles are included

<br/>


## Version 1.9.6 (2025-08-27)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_196.zip)
CRC-32: `62E848CB`  
SHA-256: `20d244a0bba4ee630afa2cf2bc4c946af8ef7637e8d69d723d6b42c4d0ab94b1`

### Changelog:
- Rolled in '1.9.5wp' with some changes

<br/>



## Version 1.9.5 (2025-07-21)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_195.zip)
CRC-32: `BE3560BF`  
SHA-256: `23fe446ddbda7ac1467a6496e37221b7c91cb5fa1f4c79213a37874c2c1bc696`

### Changelog:
- Optimized sync settings for 480p

<br/>

## Version 1.9.4 (2025-07-17)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_194d.zip)
CRC-32: `B279B308`  
SHA-256: `e4e48360e7ab89be2d521de30f1d99faaa967de052fdd12923e1b9bd09135941`

### Changelog:
- Adjusted analog sync parameters
- Redistributed quantization error for Biliner Soft filtering
- Sub-verson d

<br/>


## Version 1.9.3 (2025-06-22)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_193.zip)
CRC-32: `D25C9C9C`  
SHA-256: `ea3586fbdf3eba2cdcc2f7c713076c710b263437a6f01f3c690df583972eeabc`

### Changelog:
- Added Adaptive Triple Buffer (A. Buffer) to the sync options. Adaptive triple buffer automatically switches to a buffered 50 Hz output for ~50 Hz sources and back to a buffered 60 Hz output if the source goes back to ~60 Hz. It is best to use a 60 Hz modeline.
- Added "TBC" to the sync options. TBC is similar to gen-lock but with additional clean up of the input frame rate and slower convergence.
- Added "Target Decimate" to the HDMI Input menu. This makes the decimation in MiSTer DV1 and ADAC modes less aggressive and aims to modify the decimation to the specified output active pixels (as close as possible). Useful for CRT profiles that do not work well with full decimation.
- Enabled Smooth I/P for HDMI sources. Note: slow response on the HDMI source side as well as functions like DV1 auto crop may cause the transition to have glitches.

<br/>


## Version 1.9.2 (2025-06-21)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_192.zip)
CRC-32: `551D1CEB`  
SHA-256: `be781bc22601f216af10835e8093d1779e53740062d4122847c7a0bc551db8b1`

### Changelog:
- Fixed bug that prevented smooth I/P from working on 288p/576i sources
- Tweaks to auto decimation detection algorithm
- Cleaned up SDP menu layout for CE model to expose sync and standard controls

<br/>



## Version 1.9.1 (2025-06-20)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_191.zip)
CRC-32: `5BF7977A`  
SHA-256: `841dc9a81a4bed33657ab291f33cf77e9a4de6eecd83382d19f443b66424e456`

### Changelog:
- New feature: Seamless 240p <-> 480i and 288p <-> 576i switches for analog video
- Deinterlacer Menu -> Smooth I/P Switch
- Note: once enabled, 240p/288p use the same profile settings and storage as 480i/576i
- Note: 240p/288p will now report as 480i/576i, just like on a PVM
<br/>



## Version 1.9.0 (2025-06-19)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_190.zip)
CRC-32: `B8E14D87`  
SHA-256: `24452cc74fe256cebc60f318bd241d6678501b4012dca250fe7b1645e68c6217`

### Changelog:
- Internal optimization

<br/>



## Version 1.8.9 (2025-06-17)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_189.zip)
CRC-32: `86EC8831`  
SHA-256: `8a106ff73dead927abfdd3bd7860cbae0feb75b4318e556e173e4bd309d3d0c9`

### Changelog:
- Further refined pixel phase detection algorithm to minimize shifting between related decimation factors (8/4, 10/5)
- Horizontal crops and scales should be matched between the factors to minimize shifting
- For example if decimation factor has horizontal crops of Right: 42, Left: 69 at decimation factor 8, the crop should be Right: 82, Left: 138 at decimation factor 4
- It may be easiest to just leave all crops at 0/0 unless there is a specific need to trim the horizontal edges

<br/>




## Version 1.8.8 (2025-06-16)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_188.zip)
CRC-32: `89766584`  
SHA-256: `fdf9bb002e8837bf96b19e5b8869c36b689e1d6c967e263166269d706b384d55`

### Changelog:
- Further tuning of N64 de-blur algorithm
- Minor optimization of Decimation 10/5 and 8/4 disambiguation
- Modified 384 kHz audio init mode

<br/>

## Version 1.8.7 (2025-06-11)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_187.zip)
CRC-32: `0D41F819`  
SHA-256: `1dfb1f1032b67994362d3115ac79c7c36d92d83f60170c5ea15f1a589bd0aa58`

### Changelog:
- Changed auto-phase save/recall process on changes in decimation factor

<br/>


## Version 1.8.6 (2025-06-07)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_186.zip)
CRC-32: `1AF32B66`  
SHA-256: `5450073d9a0d983214d292cbdec6d7e2bac80b0ea0498ee843ff3589254569ce`

### Changelog:
- Fixed audio balance min/max bug
- Fixed Decimation control GUI display bug for the RT4KCE when auto sampling is enabled
- New analog pixel edge detection algorithm to align decimation phase selection, minimizing annoying horizontal shifts when auto-phase selects a new phase position

<br/>



## Version 1.8.5 (2025-06-05)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_185.zip)
CRC-32: `1564376C`  
SHA-256: `0101f1612eaddbeb509c689846ac2ef501d1d71f847a759aaa0ae4a4298227fa`

### Changelog:
- Added audio right/left balance control for analog sources

<br/>


## Version 1.8.4 (2025-06-04)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_184.zip)
CRC-32: `428D1FFA`  
SHA-256: `4860b93ac6adac84f29bbfbcf8456dbbcfad850e3ecc31263fc58b681813860c`

### Changelog:
- Added audio VU (peak) meter to the audio input menu
- Real time display of audio levels for analog audio inputs to help identify clipping
- RT4KCE looks for 'default_ce_fbx.bmp' (thank you FirebrandX for cleaning up the banner)
- Banner supports 1 layer of subfolders

<br/>



## Version 1.8.3 (2025-05-30)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_183.zip)
CRC-32: `AC5053C3`  
SHA-256: `d5d046438492397a2c14684af5d17504f7fba982905f9451eb7332270e019e07`

### Changelog:
- Added de-blur function for Decimation Factors 8/4
- Enabled in Sample Date Detection Menu -> De-blur Dec. 8/4
- Analyzes image to see if Decimation Factor 4 (e.g., N64 640 wide) is the result of simple bilinear upscaling
- If bilinear upscaling is found, Decimation Factor 8 will be used (e.g., de-blurring N64 640 -> 320)

<br/>

## Version 1.8.2 (2025-05-24)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_182.zip)
CRC-32: `4628B522`  
SHA-256: `4bf2a7b005b7b245d2ded9a2af9a13db2ef350b03ea7c38a67de4b5606d7284b`

### Changelog:
- Added 192 kHz and 384 kHz analog audio sample rates
- 384 kHz may be out of spec
- Audio gain levels now equalized between 48 kHz, 96 kHz and 192 kHz
- Fixed bug where changing the audio sample rate resets the gain

<br/>

## Version 1.8.1 (2025-05-19)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_181.zip)
CRC-32: `A90953B5`  
SHA-256: `aa5d0cc2f08f298cd875b3310ae1ffd1f01445f6f51e20dca83c7926956b973d`

### Changelog:
- Expanded CRT beam sim from 1:4 to 1:8 (output frame rate can be 8x input)
- Clean up of auto phase algorithm to reject false positives
- On demand autophase and continuous autophase use identical methods

<br/>

## Version 1.8.0 (2025-04-19)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_180.zip)
CRC-32: `749BA614`  
SHA-256: `96749cd92dc56f36e0b8da89fa0077fc46409bae9dfd091463dbe7edc728bbc7`

### Changelog:
- Internal bug fixes
- Addressed issue with green lines in SDP mode (found in a small number of units)

<br/>

## Version 1.7.9 (2025-03-30)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_179b.zip)
CRC-32: `45052FFE`  
SHA-256: `15559087d48504e01af83dc7e05e27b5b5c6b6333cc6eb79be3435a4fbe7ee77`

### Changelog:
- Further internal optimizations

<br/>

## Version 1.7.8 (2025-03-26)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_178.zip)
CRC-32: `4464E165`  
SHA-256: `595a500ce0818fd2394153c06a7b476cf15ccce4696a0020226a983fdf124679`

### Changelog:
- Modified sync thresholds further

<br/>

## Version 1.7.7 (2025-03-21)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_177.zip)
CRC-32: `BE9653A4`  
SHA-256: `57a3b0f3ca864bb829c26404fa47fda2648f0327313f518d2ca24d7c42b3bced`

### Changelog:
- Modified sync processor settings

<br/>

## Version 1.7.6 (2025-03-01)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_176.zip)
CRC-32: `A4CB5124`  
SHA-256: `9b5cbbda68877334233603b7ea5f3b215c56676c4d020aec228dbd01f4752273`

### Changelog:
- Fixed some issues related to audio and HDR glitching through HDMI switches

<br/>

## Version 1.7.5 (2025-02-27)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_175.zip)
CRC-32: `C4F55C29`  
SHA-256: `d1db97f67d1b094b2f87218c876e46d89d96a3c8ec02a70fbd4e9c3c4f06b5fb`

### Changelog:
- Fixed line bug in RT4KCE
- More internal optimizations
- Tuned inverse 2:2 to reduce false unlocks.

<br/>

## Version 1.7.4 (2025-02-17)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_174.zip)
CRC-32: `A7C07F7A`  
SHA-256: `9ad552b6880d686d513b764d8ce7ffcdf464491ec42a3bb981c67ff688696ae2`

### Changelog:
- Internal fixes and optimizations
- Added RT4KCE image to this package

<br/>

## Version 1.7.2 (2025-01-11)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_172.zip)
CRC-32: `2EA850F2`  
SHA-256: `bb2c56f963379e02e723b7b9d8d54284779c7efce380cd9aebe0da1a5e8cc1e9`

### Changelog:
- Added Beam Steepness and Phospher Glow controls to Rolling BFI
- Higher Beam Steepness results in less blending between each phase for increased motion clarity but more tearing
- Phospher Glow implements a version of Timothy Lottes MPRT to simulate phospher decay and restore lost brightness but higher levels reduce motion clarity
- Added explicit phase resynchronizer to unify the inverse 3:2 and 2:2 counters
- Fixed edge crop shift due to new pipeline additions

<br/>

## Version 1.7.1 (2025-01-06)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_171.zip)
CRC-32: `EF416BB1`  
SHA-256: `48a9f11a84a5a3cdb1d446fd1ce79dac2a245d5099c2d928fac23116c10fe28f`

### Changelog:
- Added CRT Beam function to the list of BFI Blending modes to generate a rolling BFI
- CRT Beam requires pipeline to have the correct input gamma and output gamma to be set (usually 2.2 - 2.4) or in HDR mode
- Fixed null pointer bug when decoding 'remote' serial commands with no argument
- Added cop to disable previous field reads when Bob deinterlacer is used

<br/>

## Version 1.7.0 (2024-11-27)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_170b.zip)
CRC-32: `4D8EC4B6`  
SHA-256: `61a986f27ced4556250c726d8e6d1cadd2adbc6c96e58ae65e74e028325a9137`

### Changelog:
- Modifed S/PDIF sample rate detection

<br/>

## Version 1.6.9 (2024-11-09)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_169.zip)
CRC-32: `40B12EFC`  
SHA-256: `10edb752f03b22624fc2e2e6782752711865dcc83ca9f554028940489e7cfce7`

### Changelog:
- Re-ordered SVS IR code command
- Enabled BFI strobe factors that are not power of 2
- Clean up of string code

<br/>

## Version 1.6.8 (2024-11-03)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_168.zip)
CRC-32: `66248CB5`  
SHA-256: `ce239e4c9adf2d3cfb179e67c07ba5aae41de5111929bfbffe69c620380c44d8`

### Changelog:
- Cleaned up IR remote control codes to conform with NEC standard
- Diagnostic screen now reports IR address and command instead of raw bit pattern
- Custom IR command set can be loaded from the SD card by putting the file 'ir_command.txt' on the SD card root
- Fixed profile menu bug where power on profile was cut off
- Fixed minor bug in SVS auto load profile name
- Added ability for SVS switch to emulate IR commands over serial

<br/>

## Version 1.6.7 (2024-11-02)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_167.zip)
CRC-32: `47AF742A`  
SHA-256: `d2fd46f04495992fad8cb1787ef1e3e0ab53e34fbcf04220d7fc40023ceb0f4b`

### Changelog:
- Added support for SVS switch auto-loading
- Similar function to DV1 (auto-loading enabled in the 'Profile' menu)
- When SVS signals new input, RT4K checks the /profile/SVS subfolder for a matching profile
- Profiles need to be named: 'S\<input number\>_\<user defined\>.rt4'
- For example, SVS input 2 would looke for a profile that is named S2_SNES...rt4
- If there's more than one profile that fits the pattern, the first match is used
- Other devices may also use this system by sending SVS commands through either serial port
- SVS NEW INPUT=\<input number\> triggers an auto profile load
- SVS CURRENT INPUT=\<input number\> is a keep alive signal that tells the RT4K a switch is connected. This should be sent ~1-2 seconds

<br/>

## Version 1.6.6 (2024-11-01)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_166.zip)
CRC-32: `E65DEB58`  
SHA-256: `92C9397A6921EEED05C9A9C8FDA1BD31E01367131F1F7F9E5EA056F3308AB0B9`

### Changelog:
- Added serial command infrastructure over HD15 and USB
- HD15: RT4K TX on Pin 12, RT4K RX on Pin 15, 9600 bps 8-N-1, open drain
- USB: FTDI RT232R, 115200 bps 8-N-1

<br/>

## Version 1.6.5 (2024-10-20)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_165.zip)
CRC-32: `F76A00A3`  
SHA-256: `9cd7cc27c2fe9a307c30b81750037ae451ead590acb3b67009e6b7ef87da6c73`

### Changelog:
- Slight modification to 240p and 288p sync processing
- Auto auto-phase (the one used for auto decimation/auto sampling) now uses the same dynamic gradient flow optimization as the manual auto phase from 1.6.3 to minimize ringing

<br/>

## Version 1.6.4 (2024-10-19)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_164.zip)
CRC-32: `E66A5BD2`  
SHA-256: `6e73acf54b4ed616dca909f827cbd4c21296cc8c38d4b82b6ce521bef4b5941c`

### Changelog:
- Gen-Lock now uses new algorithm with enhnaced frequency locking and glitch minimization
- May help prevent further video/audio drops during frame rate changes on picky equipment such as Avermedia capture cards

<br/>

## Version 1.6.3 (2024-10-17)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_163.zip)
CRC-32: `D5312BE2`  
SHA-256: `2ACA22CB2AF1FE75D6255E59AE19ACAC0DBE2B670FFFD3CF1D1C13EF2F8BFF0C`

### Changelog:
- Adjusted *manual* auto-phase algorithm to look for valid phases that do not have ringing artifacts
- Fixed cut right pixels in 640x480p60 PC mode

<br/>

## Version 1.6.2 (2024-10-11)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_162.zip)
CRC-32: `D2B55610`  
SHA-256: `691B47BAB39ECB6743D6C7F6D9FFBB12F8C9C2C512B3EA3ADE2F3D514F5481DA`

### Changelog:
- Discovered and fixed some cases where 240p -> 480i was not being detected correctly
- Auto sleep now has a warning and can be cancelled with a button press

<br/>

## Version 1.6.1 (2024-10-03)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_161.zip)
CRC-32: `A67E183E`  
SHA-256: `30AEDA50A5805709B2AF72C416BF085B5AB353B0FAB51A24F0512BABCD523DE4`

### Changelog:
- Possible fixes to various sleep/auto power glitches
- Fixed some bugs that was causing S/PDIF sample rate to be detected incorrectly possibly leading to audio glitches

<br/>

## Version 1.6.0 (2024-09-28)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_160.zip)
CRC-32: `0335A147`  
SHA-256: `1f5fdd17317eef0129a2d85a3be5ff6d948da68c509e5c8772e426d2b84a35ce`

### Changelog:
- Added auto-sleep timer if no signal is detected for a specified length of time
- Added the ability to default to sleep on cold boots (inserting USB power)
- Settings are in the OSD/Firmware menu
- Settings are saved on the SD card and are global, not profile specific

<br/>

## Version 1.5.9 (2024-09-27)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_159.zip)
CRC-32: `31852AC7`  
SHA-256: `B9A49541FC93C654C6D07231B3297A02832387B12B7B7206FDF38A48FEED7891`

### Changelog:
- Reconcilled various sync adjustments for 480i, 576i and 1080i on RGBHV
- Fixed various collateral damage due to accomodating interlaced video in RGBHV

<br/>

## Version 1.5.8 (2024-09-24)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_158.zip)
CRC-32: `CDE56C85`  
SHA-256: `FC1196709343B7CEB5945EF511D1CDB301A6E268440174B09544CC15C99704DB`

### Changelog:
- Fixed 576i detection in RGBHV mode
- Added placeholder for Legal/Regulatory notices

<br/>

## Version 1.5.7 (2024-09-23)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_157.zip)
CRC-32: `B3FE25CC`  
SHA-256: `B292BFC8D976181603795365618AD546B0EB8FF376D6606AB0B0D898B3D0C823`

### Changelog:
- Fixed quirks that stopped interlaced video from RGBHV sources

<br/>

## Version 1.5.6 (2024-07-24)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_156.zip)
CRC-32: `6A5F1615`  
SHA-256: `80107dca81fb5bc1f73226f72da097f14885bc4e6adc1a28a58c43ae3608168f`

### Changelog:
- Audio auto-mute only active when HDMI IN is the active audio source
- Fixed bug where saving new profiles not not refresh the file load selection menu
- Added built in support for detecting 1366x768 PC resolution

<br/>

## Version 1.5.5 (2024-08-04)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_155.zip)
CRC-32: `00C24B25`  
SHA-256: `b4a4fe2306d2b639978652eedde22a741d78d2c21df538df3b53bea9f6209680`

### Changelog:
- Auto mutes audio output when there is no video signal to prevent garbage being injected into the sound
- Fixed inverse 2:2 cadence break

<br/>

## Version 1.5.4 (2024-07-20)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_154d.zip)
CRC-32: `D246896D`  
SHA-256: `648de38e6678bbd523212ca057f58683d383dbaa209fa570159888aea1f80ad6`

### Changelog:
- File selection box remembers previous sub-directory and cursor position when recalled again

<br/>

## Version 1.5.3 (2024-07-17)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_153.zip)
CRC-32: `CB28EB9D`  
SHA-256: `B20E8A3E520FC631BDF34394AE06EB510F27BE7E6E0C37154ECD8186C5097299`

### Changelog:
- Minor change to VGAHV input mode to optimize LPF performance at high input resolutions
- May become official release if no problems observed

<br/>

## Version 1.5.2 (2024-07-14)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_152.zip)
CRC-32: `B78FB41F`  
SHA-256: `60841e9f6309f0638348a244c9073af44c17a2be7868cfd411988513ef8e30ef`

### Changelog:
- Added logic to properly handle Gen-Lock and Frame-Lock so that sync happens on the correct field
- Deinterlacer controls have no effect when the output is also interlaced
- Shifted mask by one pipeline clock

<br/>

## Version 1.5.1 (2024-07-12)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_151.zip)
CRC-32: `E63E310C`  
SHA-256: `b95462b4c6af74b6b9284cc67b311a8cfcc55428d44344ccaa1655c9b88769a6`

### Changelog:
- Added ability to generate interlaced output timings (see modeline examples below)
- Note the vertical active size is defined as the total of both fields, whereas the porch and sync are defined by f0
- Menu now works in 240p output using temporal downscaling
- HDMI output automatically enables pixel repeat for low clock rates
- Example modelines below:
- 1920, 88, 44, 280, 1, 1080, 2, 5, 22, 1, 59.94, "1920x1080i59.94", 1
- 720, 16, 62, 138, 0, 480, 4, 3, 22, 0, 59.94, "720x480i59.94", 1
- 720, 16, 62, 138, 0, 240, 4, 3, 22, 0, 60, "720x240p60"

<br/>

## Version 1.5.0 (2024-06-30)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_150.zip)
CRC-32: `D694AB62`  
SHA-256: `07c257ee52fef2677aff8a70218e36cba67990a9a0e95447f339b434e8e49c8c`

### Changelog:
- Replaces 1.4.9
- Fixes error in .bmp importer

<br/>

## Version 1.4.9 (2024-06-30)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_149.zip)
CRC-32: `A63568F3`  
SHA-256: `39bb2edfa67585cd6c8062095cc1b09dd5f1f2f6e0695dc71eaab8c66e80581d`

### Changelog:
- Added alpha keying for masks
- Masks must be saved as 32-bit .bmp files
- Any pixels with the alpha layer having an intensity of 105 (0x69) will be drawn exactly as-is with no blending
- All other codes or absence thereof will be treated as before (full backwards compatibility)
- See 'DMG-115x_alpha.bmp' as an example (credit to billgonzo for original)

<br/>

## Version 1.4.8 (2024-06-23)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_148.zip)
CRC-32: `C91F07DD`  
SHA-256: `88cd08726be5a096a5ce959279e6b7cffd88930f4a8e1d17127c9fff552319fb`

### Changelog:
- Fixed EDID issues related to HDR and causing DVI only operation
- Disabled 3D comb when S-Video is used

<br/>

## Version 1.4.7 (2024-06-05)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_147.zip)
CRC-32: `6262C9FE`  
SHA-256: `D7FCAA51191271BCE7CC6FC07027F95BC49976C81C27B76E6C2533AA3039C561`

### Changelog:
- Added the ability to pass HDR10 and HLG from input to output
- RT4K EDID modified to allow for HDR sources
- When HDR sources are applied, all color correction controls are disabled
- Added the ability to auto-load DV1 profiles
- If enabled, will check for a profile with the name that matches the core name in the DV1 sub-folder (for example SNES Core = /profile/DV1/SNES.rt4)
- More multi-fpga internal optimization

<br/>

## Version 1.4.5 (2024-05-11)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_145.zip)
CRC-32: `2D22BA6B`  
SHA-256: `62db970b9608e93c266925346e62d7ed9ac5a90b28ff92ba43862a4f0ea355d8`

### Changelog:
- Minor update
- Added groundwork for multi-FPGA image support
- Automatic detection of out-of-order HDMI output and reset

<br/>

## Version 1.4.4 (2024-05-09)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_144.zip)
CRC-32: `7A415229`  
SHA-256: `7dfae4c388e44b8af86392ca3b831f3567af9a4f5facd2b5356817525d9c54c9`

### Changelog:
- Fixed bug preventing 1080p YPbPr detection
- Improved overall analog sync processing reliability
- Adjusted default trims for 720p, 1080i and 1080p to eliminate left hand black edge

<br/>

## Version 1.4.3 (2024-05-06)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_143.zip)
CRC-32: `DA2A24C7`  
SHA-256: `b42db528b24b9872fd4089e8243545baf259ca640046268cad9b96ec2d277bae`

### Changelog:
- Improved detection of PC/RGBHV sources to reduce false "Unknown" mode states
- Increased GENLOCK capture range to +19% to capture 70 Hz DOS sources with a 60 Hz modeline (reminder 4K70 is not supported)

<br/>

## Version 1.4.2 (2024-04-27)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_142.zip)
CRC-32: `60728C8D`  
SHA-256: `0be711173c5b22b82d9b1643f01f7518bf07e22ce9bc2c7a9e24ab936aecbcc2`

### Changelog:
- High precision IIR filter to minimize ghosting
- Fixed 3D comb bug in 240p modes
- Candidate for next "Official" release (again)

<br/>

## Version 1.4.1 (2024-04-13)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_141.zip)
CRC-32: `03D8232C`  
SHA-256: `c1ed61c62699dbf7b9959cce9a340b8016ff3a3e25beb2e1346669ba853a8e42`

### Changelog:
- Improved low angle detection
- Candidate for next "Official" release 

<br/>

## Version 1.4.0 (2024-04-12)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_140.zip)
CRC-32: `7656C43A`  
SHA-256: `69cd773e749c3e634e76a78ec19bd913158e58e50a0970e6a6e6bd5bbe5b64ba`

### Changelog:
- Edge Adaptive deinterlacing status moved to "no longer disapproved by Extrems"
- Fixed various edge case failures of the new MADI related to MiSTer DV1 and high output frame rates
- Modified Freesync VRR metadata
- Added VESA VRR injection
- Improved output Gamma/PQ quantization (thanks Extrems for contributing the code)
- Candidate for next "Official" release 

<br/>

## Version 1.3.9 (2024-04-10)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_139.zip)
CRC-32: `A9629C97`  
SHA-256: `b1b61de04f32c8d8faa7e5331ebc688941ab51fb53db4f20e72eb42dcb17b284`

### Changelog:
- Further improvements in Edge Adaptive deinterlacing
- Reduction in artifacts and wrong edge selections
- This feature is still not Extrems Approved (tm), pls no troll

<br/>

## Version 1.3.8 (2024-04-09)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_138.zip)
CRC-32: `29B7D33B`  
SHA-256: `53fbad0ce852709ed8100825dded823c479b4789f5c15b1974866cef94d1a308`

### Changelog:
- Improved Edge Adaptive deinterlacing
- This feature is not Extrems Approved (tm), pls no troll

<br/>

## Version 1.3.7 (2024-04-02)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_137.zip)
CRC-32: `748AB716`  
SHA-256: `bc343aaba8b1e818292e39020d80ad49e9bcff11b5679a12182c64b39f27e9f2`

### Changelog:
- Added Edge Adaptive (WIP) interpolation for Motion Adaptive Deinterlacer
- "Interpolator" options are now: Linear (Bob) and Edge Adaptive (Smoothed Bob)
- Edge Adaptive interpolation can signficantly improve image quality, especially for 3D games and eliminate the "jaggy" effect during motion
- Max threshold added back in

<br/>

## Version 1.3.6 (2024-04-01)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_136.zip)
CRC-32: `A0337A45`  
SHA-256: `4fe67d58280d160c24ef8aeb1ed1bd1d8c1a70e573dd52a5de74931b40b1e6a7`

### Changelog:
- Early build of next-generation Motion Adaptive Deinterlacer
- Enhanced motion-vector estimation
- False combing nearly eliminated
- Tuned thresholds per the Intel VIP Suite documentation
- "Max" sensitivity for MA removed
- Default "Noise Threshold" now 0

<br/>

## Version 1.3.5 (2024-03-25)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_135.zip)
CRC-32: `8413FD44`  
SHA-256: `e41ee680f9958812126bf88ee89e1cad540b4a360df6ed272953d02d8593edf9`

### Changelog:
- Added HLG HDR implemention with proper color conversion and perceptual quantization
- For HLG, the Input Gain control under the "Color Correction" menu should be used to tune the intensity

<br/>

## Version 1.3.4 (2024-03-15)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_134.zip)
CRC-32: `8ED35E79`  
SHA-256: `e07f92bcbe02cde0769add99b18b59d7acc4d74c1f9b712d0460bf31aae0d3f4`

### Changelog:
- Fixed small OSD bug in 1080p

<br/>

## Version 1.3.3 (2024-03-13)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_133.zip)
CRC-32: `A7F56A75`  
SHA-256: `b811621c6fba8e6729c0acca6b658593192ef4421cfd7b48efa309cf931db46e`

### Changelog:
- PAL Line Averaging automatically disabled for non-PAL sources
- Enc. -> Enh. S-video
- Fixed repeated line at the top of the screen when scanlines are on

<br/>

## Version 1.3.2 (2024-03-09)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_132.zip)
CRC-32: `18A6D047`  
SHA-256: `ecf965ad42f3d43ef13f1c4dd51269d45633d2589566c81e3ff8c0b027ca5a98`

### Changelog:
- Fixed bug that broke enhanced S-video luma/chroma registration for NTSC-type sources

<br/>

## Version 1.3.1 (2024-03-08)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_131.zip)
CRC-32: `94376E67`  
SHA-256: `7932a3e5603eef581c72721edefa4fb6847e52c50e6c1cacfb65d27eab036a0a`

### Changelog:
- 3D comb and 2D Y/C modes are separate options to allow the user to select which 2D mode is used as a fall back during motion
- 3D comb enabled for 240p sources to improve image quality for systems like the NES and TG16 and eliminate composite jitter in captures/triple buffer
- It may be useful to increase the 3D Noise Threshold for game consoles vs regular video
- Fixed bug where SDP standard was not reported in enhanced S-video
- Recalibrated enhanced S-Video for both NTSC and PAL
- Default Chroma Bandwidth changed to 'High'
- Massively improved chroma response for both regular S-video and enhanced S-video
- Blank change res default off (can interefere with wonky sources like atari or VHS). Turn it on only if you NEED it
- Added option to disable PAL delay line

<br/>

## Version 1.3.0 (2024-03-02)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_130.zip)
CRC-32: `49D64C8E`  
SHA-256: `41c898130cb88fa46431ef64ebd9492eeecd2a4ef6e4a34f6f97c83650c5febf`

### Changelog:
- Cleaned up thresholding controls for the 3D Comb
- Low setting quickly falls back to 2D mode, while the Medium and High settings favor the 3D mode
- The default setting for the 3D comb is somewhere between Low and Medium
- Fixed bugs that prevented 3D comb and Inverse Telecine from working together
- Inverse 3:2 Telecine might need the 3D comb to be set to Low or Default to prevent artifacts
- Normal video can use a higher threshold to aggressively remove composite video artifacts
- Further optimizations in Inverse 2:2 Telecine to minimize glitches during cadence changes
- Calibrated Enhanced S-Video for PAL
- Automatic detection of S/PDIF signal loss and auto-reset 

<br/>

## Version 1.2.9 (2024-02-29)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_129.zip)
CRC-32: `9142EEC1`  
SHA-256: `3d9f6f339f639f56e0d27b0ad27255cfd5c5029b554e348e5e244f9819ee3214`

### Changelog:
- Complete re-write of the 3D comb filter algorithm
- 3D comb now searches multiple fields for motion and across both luma and chroma
- Improved analog noise rejection for XBR smoothing filter
- Overall optimization of FPGA to free up multipliers and RAM

<br/>

## Version 1.2.8 (2024-02-26)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_128.zip)
CRC-32: `B8FA90A5`  
SHA-256: `9f50948668214246fb2ae3d641a1b096e215005b1d08f3003881c6744e7b99fc`

### Changelog:
- Reverted Gen Lock optimization code to 1.2.4
- Fixed incorrect field ordering in the Inverse 2:2

<br/>

## Version 1.2.7 (2024-02-24)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_127.zip)
CRC-32: `9C477D57`  
SHA-256: `e7e60c51e074f88f14951cd833c1268719a111cd3a159aa822308c5195c950d4`

### Changelog:
- Hard resolution changes (i.e. 240p <-> 480i) are detected and masked to provide a smoother experience
- Default on, this can be disabled in the scaling menu (Blank Res. Change)

<br/>

## Version 1.2.6 (2024-02-20)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_126.zip)
CRC-32: `B8FA90A5`  
SHA-256: `9f50948668214246fb2ae3d641a1b096e215005b1d08f3003881c6744e7b99fc`

### Changelog:
- No signal threshold for SDP sources increased
- Default color for the SDP decoder and HDMI RX now black (this is seperate from the RT4K blanking/crop color)
- Fixed bug that stopped inverse telecine from working for certain lower resolution sources
- Chroma offset control for Enhanced S-video is back

<br/>

## Version 1.2.5 (2024-02-18)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_125.zip)
CRC-32: `1CCC365F`  
SHA-256: `de914a94ab740515ae65d45400709debf13a155a4941e49cba16be069b86aeae`

### Changelog:
- Cleaned up XBR smoothing filter
- XBR now has two modes: Level 1 (45 degree angles only) and Level 2 (30 and 60 degree angles).
- XBR now has multiple options for analog noise control

<br/>

## Version 1.2.4 (2024-02-14)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_124.zip)
CRC-32: `E33EC9FB`  
SHA-256: `fcd9a1a7a44f02807585bc0b10c7b5ee564932133f3cd3a61b0d92529887941f`

### Changelog:
- Fixed MiSTer Decimation  Control locking out when Decimation Mode is set to manual
- Fixed CRT Sim mode
- Very rough draft of XBR smoothing filter (in the Image Proc. Menu)

<br/>

## Version 1.2.3 (2024-02-11)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_123.zip)
CRC-32: `E1751263`  
SHA-256: `6dc61b8c91f86898dfea3d55c36134ccaa345657e70c20ad5577fc000166e858`

### Changelog:
- Enhanced S-video detects and auto-aligns the luma and chroma offsets
- Enhanced S-video default chroma offset tuned across multiple sample rates
- Scaler changes are now fully buffered and synced
- Auto-sample/decimation changes for analog signals should now be smooth
- MiSTer/Analogue direct video decimation changes (i.e. when the Menu OSD opens) should now be smooth

<br/>

## Version 1.2.2 (2024-02-06)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_122.zip)
CRC-32: `7FAADF53`  
SHA-256: `e3eda87357be35996ea0060cfbbffcc598c744b97eb75837cbf5586d23964f46`

### Changelog:
- [NEW FEATURE] Enhanced S-Video with far higher luma resolution than standard decoders
- Avalible for S-video connections on the HD-15 port ONLY
- Added full interpolation of Cb and Cr channels compared to the version in the beta firmware
- Consider it highly experimental
- Improved Analogue auto-decimation
- MiSTer menu core auto disables decimation
- MiSTer DV1 auto-decimation now has two modes: Infoframe uses the DV1 infoframe sent by the core. Measure dynamically analyzes the image and calculates the decimation without relying on metadata.
- Automatically falls back to Measured value in case core provided information is not avalible

<br/>

## Version 1.2.1 (2024-01-28)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_121.zip)
CRC-32: `2A552631`  
SHA-256: `63ab8f92aee6689733711a7547bbeb1cbde1e6a5e256174cb814851960220cba`

### Changelog:
- Complete re-write of Inverse 3:2 algorithm
- Inverse 3:2 deinterlacer far more responsive and stable for 480i sources
- Futher optimization of Inverse 2:2 deinterlacer (FFX playable?)
- Added ability to turn off auto decimate for A/DAC mode

<br/>

## Version 1.2.0 (2024-01-26)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_120.zip)
CRC-32: `A61D5BD2`  
SHA-256: `b0665343c644453b0e4927f54b6da25de24f85a2f23e1b61b4248c9936124659`

### Changelog:
- Further complete overhaul of the inverse 2:2 telecine deinterlacer
- Lowered minimum frequency range for Gen Lock / Frame Lock

<br/>

## Version 1.1.9 (2024-01-26)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_119.zip)
CRC-32: `6C7AABCC`  
SHA-256: `e7960afbe0c9f9e099bbc3f1716ae1f2c27d0afdfe6087b5a05eec91fb576df2`

### Changelog:
- Fixed A/DAC detection bug
- Fixed GenLock introduced in 1.1.8
- Added additional reset logic to the HDMI TX control
- CSC block buffers input signals to improve timing
- Inverse 2:2 re-written to avoid memory collisions, should improve detection
- Added cop to disable inverse 2:2 telecine for progressive modes

<br/>

## Version 1.1.8 (2024-01-21)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/05b0e1ac81b5d868af195d3b306748b37a11e7b2/RetroTINK-4K/Experimental/rt4k_118.zip)
CRC-32: `2FCC1715`  
SHA-256: `3c0865755d6979234f258c33cdfe3914b5d1084c35154d4df0c9488cc493f383`

### Changelog:
- Analogue consoles, when used in DAC mode are automatically decimated
- Replaces older method which only guessed at the decimation factor
- Name of the Analogue console is now displayed in the A/DAC menu

<br/>

## Version 1.1.7 (2024-01-20)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_117.zip)
CRC-32: `1EAEAF51`  
SHA-256: `6220de053a6c72e203b9ddc79e1ab8fc6a8cc175974fdf9f4f79a96dd8da2141`

### Changelog:
- Fixed pseudo-interlace menu display bug
- Added Limited Range option to the HDMI Output Menu
- Added Dithering option to color correction menu
- Fixed Saturn cop for 455 and 910

<br/>

## Version 1.1.6 (2024-01-20)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_116.zip)
CRC-32: `7E14704E`  
SHA-256: `57b10fd1c8e6c34785db8460b6614ddf9ca12bb3e0b9d405ec50ffbc8b50c9f8`

### Changelog:
- [NEW FEATURE] Pseudo Interlaced Scanlines to the Image Processing menu
- Presents progressive sources with interlacing (i.e. 720p -> 1440i or 720p -> 720i)
- Saturn detection thresholds tuned
- Fixed vertical pre-scale control cop for CRT simulation deinterlacing mode
- Fixed SPD infoframe bug when VRR is off
- Possible cleanup of the HDR infoframe

<br/>

## Version 1.1.5 (2024-01-19)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_115.zip)
CRC-32: `8AFB382E`  
SHA-256: `3511e8a141504afea7ee843048cd6b2918bb243a5b33fce3c0cb62b165685203`

### Changelog:
- Complete re-write of the auto-decimation phase algorithm (for auto sampling)
- Fixed issues with auto-phase detection in Saturn hi-res
- Overall improved stability of the auto-phase

<br/>

## Version 1.1.4 (2024-01-17)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_114.zip)
CRC-32: `E9E3769B`  
SHA-256: `5d874dd82f6942e2a1bdc71359fc6cb8075909f9cc2426a96906551354f9a3b4`

### Changelog:
- Complete re-write of the auto-sample rate detection algorithm
- Cleaned up Saturn auto-sampling mode
- Tuned auto-phase to reject data unless there is sufficent detail in the scene
- Fixed bugs in HDMI TX control

<br/>

## Version 1.1.3 (2024-01-15)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_113.zip)
CRC-32: `81CF9156`  
SHA-256: `35d5cde045f8d6013716fde0c9cdd7d15b20b6c88ad408524b93b866618a9d25`

### Changelog:
- Improved auto sampling algorithm

<br/>

## Version 1.1.2 (2024-01-14)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_112.zip)
CRC-32: `EE25E88F`  
SHA-256: `2180d0b8b95ab65eea6d2aabdf5f7f92fe7fbd856080b4c6c1047dc28038a2ba`

### Changelog:
- Saturn mode now uses 427*7 and 455*8 as basis to have unique slots
- Improved 320/640 detection algorithm, may also benefit PS1 (for PS1 use LPF = 35 MHz)

<br/>

## Version 1.1.1 (2024-01-13)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_111.zip)
CRC-32: `C26A7E1E`  
SHA-256: `1e6d6ad5029f2aaf03068f227b3f2e7ceb9bdcba81df31a3d542613e8bf689f2`

### Changelog:
- Added Saturn auto-sampling mode
- Saturn modes only enable 320/640, 352/704 detection
- Fixed possible bug with determining low vs high resolution modes
- Increased threshold to switch between 256/512 and 320/640 modes
- Fixed page number bug in status screens
- Increased delay before IR remote repeat hits
- Left and Right jump 5 spots in the file manager

<br/>

## Version 1.0.9 (2024-01-09)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_109.zip)
CRC-32: `591B36DE`  
SHA-256: `b0f43eec664228ae38ee33244414fa821225244ca949f76779d6a953a7f537b7`

### Changelog:
- Adjusted FPGA timing for HDMI 1.4
- Increased FPGA to HDMI drive strength
- Full shut down of Wide Tolerance mode when not in use to improve loop time
- Reduced SDP output drive strength

<br/>

## Version 1.0.8 (2024-01-08)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_108.zip)
CRC-32: `E07A9083`  
SHA-256: `2b0acf9ffef00cacca9d20ee4563302cac7a983f3612a9edfe0e899d9ec71b50`

### Changelog:
- "Wide Tolerance" added to Video ADC Menu
  - Replaces older Slow Lock Function
  - Helps lock on to badly behaved sources like NEOGEO and Atari 2600/7800
  - Should be left off unless needed. May have unintended side effects for normal sources
- Fixed cop for new LCD modes to lock out H. Interp options
- Fixed proper half-phase offset in rotational modes since H and V kernel controls are swapped in RoTaTE
- MiSTer DV1 controls broken out
  - Auto decimation can be turned off
  - Auto crop can be turned off
- MiSTer DV1 core name now displayed as part of mode name
- HDCP only activates after a few seconds of continous raw HDCP frames detected

<br/>

## Version 1.0.6 (2024-01-06)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_106.zip)
CRC-32: `37239B54`  
SHA-256: `101f04d990ed526e213dbdcc4e69219213db1033513afee79062b58da8721c25`

### Changelog:
- Interpolation, Scanline, LCD and Mask effects automatically rotate CW or CCW when RoTaTe is on
- Forced PAR and allow DAR to OFF for MiSTer Generic DV1
- Compensated for decimation change when MiSTer menu is open in 1:1 PAR mode
- Unlocked Auto-crop controls in menu for HDMI sources
- New LCD effects
  - Second mono LCD pattern with adjustable horizontal size
  - GBR and RGB patterns
- Fixed RoTaTe CW crop bug
- 1440p120 changed to CVT-rb timing
- 4K50 and 1080p50 changed to CEA-861 with extra blanks instead of using their 60 Hz versions
- Changed HDCP Alert

<br/>

## Version 1.0.5 (2024-01-06)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_105.zip)
CRC-32: `00120576`  
SHA-256: `ebfcf42ea3235912dc09320717ece0d3ca159274de2d11474ed3f858599973c8`

### Changelog:
- Enabled auto-crop for HDMI sources
&ensp;- AUX1 - vertical trim only
&ensp;- AUX2 - crop active and stretch to 4:3
&ensp;- AUX3 - crop active and stretch to 16:9
- Adjusted auto-crop algorithm
- 1080p -> 1440p120 CVT-rb works now

<br/>

## Version 1.0.4 (2024-01-03)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_104.zip)
CRC-32: `54E2FFA3`  
SHA-256: `217c6727827540a60098d00905667ba5df95c8d5a9141700f31ed5478ab6e941`

### Changelog:
- Fixed hidden '.' file bug introduced when using the SD card with Mac OS X.
- MiSTer DV1 detected and parsed
  - Can be disabled in HDMI RX menu, default on
  - Automatically tunes the crops (if core provides info) and takes control of the decimation factor
  - New HDMI modes entries added for MiSTer DVI (240p, 288p, 480i, 576i and unknown/generic)
  - https://github.com/MiSTer-devel/Main_MiSTer/issues
- Added 32 kHz audio sample rate detection (diagnostics page needs to be fixed, since it still displays 44.1 kHz)
- Various FPGA optimizations and added the ability to override DE with DV1 info

<br/>

## Version 1.0.2 (2023-12-15)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_102.zip)
CRC-32: `922ADAA0`  
SHA-256: `2696b2541358e536debf4108c7336a040f690b4fc833fa7afa89282a7311301e`

### Changelog:
- Fixed file handler to ignore files/directories that start with '.'
- Added warning when disabling BFI minimum frame rate limit
- Fixed auto-decimation bug with PS1 MiSTer core
  - NOTE: Because MiSTer does not send the correct de-repetition (along with crop) meta data, you will need to manually set it in the HDMI receiver menu.
  - Usually Input Pixels = 4/Output Pixels = 1 is sufficent unless you need 1:1 PAR modes (i.e. emulating LCD) in which case, you will need to figure out the exact number

<br/>

## Version 1.0.1 (2023-12-12)

### [Download](https://github.com/RetroTINK-LLC/firmware/raw/25ed0ddf85e17d8174e92497a9d708fb7995bbdb/RetroTINK-4K/Experimental/rt4k_101.zip)
CRC-32: `776145AB`  
SHA-256: `e9a297cc1a811949b86ff1a7a57a6b8bbbd6a94980779921c899f600fe478380`

### Changelog:
- Fixed SD card read freeze bug due to unexpected read latency/timeouts
- blizzz's name fixed
- Option to disable min. BFI rate cop
