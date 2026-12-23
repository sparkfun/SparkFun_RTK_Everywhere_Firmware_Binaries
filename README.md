SparkFun RTK Everywhere Firmware Binaries
===========================================================

The line of RTK Everywhere products offered by SparkFun all run identical firmware. The [RTK Everywhere firmware](https://github.com/sparkfun/SparkFun_RTK_Everywhere_Firmware) is written for the following products:

<table class="table table-hover table-striped table-bordered">
	<tr align="center">
		<td><a href="https://sparkpnt.com/products/sparkpnt-fp"><img src="docs/img/SparkPNT_Facet_FP.png"></a></td>
		<td><a href="https://sparkpnt.com/products/sparkpnt-tx2"><img src="docs/img/SparkPNT_TX2.png"></a></td>
		<td><a href="https://www.sparkfun.com/sparkpnt-rtk-facet-mosaic.html"><img src="docs/img/SparkFun-RTK-Facet-Mosaic-L-Band.png"></a></td>
	</tr>
	<tr align="center">
		<td><a href="https://sparkpnt.com/products/sparkpnt-fp">SparkPNT Facet FP (FPL, FPM, FPX)</a></td>
		<td><a href="https://sparkpnt.com/products/sparkpnt-tx2">SparkPNT TX2 (GPS-29524)</a></td>
		<td><a href="https://www.sparkfun.com/sparkpnt-rtk-facet-mosaic.html">SparkPNT RTK Facet mosaic (GPS-24903)</a></td>
	</tr>
	<tr align="center">
		<td>Hookup Guides: <a href="https://docs.sparkpnt.com/FPL/">FPL</a>, <a href="https://docs.sparkpnt.com/FPM/">FPM</a>, <a href="https://docs.sparkpnt.com/FPX/">FPX</a></td>
		<td><a href="https://docs.sparkpnt.com/TX2/">Hookup Guide</a></td>
		<td><a href="https://docs.sparkfun.com/SparkFun_RTK_Facet_mosaic/">Hookup Guide</a></td>
	</tr>
	<tr align="center">
		<td><a href="https://www.sparkfun.com/sparkfun-rtk-torch.html"><img src="docs/img/SparkFun_RTK_Torch.png"></a></td>
		<td><a href="https://www.sparkfun.com/sparkfun-rtk-evk.html"><img src="docs/img/SparkFun_RTK_EVK.png"></a></td>
		<td><a href="https://www.sparkfun.com/sparkfun-rtk-postcard.html"><img src="docs/img/SparkFun_RTK_Postcard_Small.png"></a></td>
	</tr>
	<tr align="center">
		<td><a href="https://www.sparkfun.com/sparkfun-rtk-torch.html">SparkFun RTK Torch (GPS-25662)</a></td>
		<td><a href="https://www.sparkfun.com/sparkfun-rtk-evk.html">SparkFun RTK EVK (GPS-24342)</a></td>
		<td><a href="https://www.sparkfun.com/sparkfun-rtk-postcard.html">SparkFun RTK Postcard (GPS-26916)</a></td>
	</tr>
	<tr align="center">
		<td><a href="https://docs.sparkfun.com/SparkFun_RTK_Torch/">Hookup Guide</a></td>
		<td><a href="https://docs.sparkfun.com/SparkFun_RTK_EVK/">Hookup Guide</a></td>
		<td><a href="https://docs.sparkfun.com/SparkFun_RTK_Postcard/">Hookup Guide</a></td>
	</tr>
</table>

This repo houses the compiled binaries for the RTK Everywhere product line. 

Documentation
--------------

* **[RTK Everywhere Product Manual](https://docs.sparkfun.com/SparkFun_RTK_Everywhere_Firmware/)** - A detailed guide describing all the various software features of the RTK product line. Essentially it is a manual for the firmware in this repository.

Repository Contents
-------------------

* **/soc/esp32** - Pre-compiled RTK Everywhere firmware for the ESP32: releases (`RTK_Everywhere_Firmware_vX_Y.bin`) and release candidates (`RTK_Everywhere_Firmware_RC-<date>.bin`). Load them over WiFi or with the Uploader GUI (see [Updating Firmware](https://docs.sparkfun.com/SparkFun_RTK_Everywhere_Firmware/firmware_update/)).
* **/gnss** - GNSS receiver firmware, one folder per receiver: lg290p, mosaic-x5, um980, zed-f9p and zed-x20p.
* **/imu/im19** - Firmware for the IM19 tilt sensor.
* **/lora/stm32wl** - Firmware for the STM32WL that runs the LoRa radio. See [Updating STM32 Firmware](https://docs.sparkfun.com/SparkFun_RTK_Everywhere_Firmware/firmware_update_stm32/).
* **RTK-Everywhere-Firmware.json** and **RTK-Everywhere-RC-Firmware.json** - The latest release and release candidate, read by the firmware when it checks for an update over WiFi.
* **RTK-Everywhere-Variants.csv** - The firmware for every part of each product (ESP32, GNSS receiver, IMU, LoRa radio), used to update all of them over WiFi.
* **/PreviousVersions** - Older release candidates.
* **/STM32_LoRa** - Older LoRa firmware for the RTK Torch (v2.0.x). Current images are in /lora/stm32wl.
* **/Uploader_GUI** - A link to the [RTK Uploader Repo](https://github.com/sparkfun/SparkFun_RTK_Firmware_Uploader) which contains the GUI for updating the ESP32 firmware on RTK units. See [Updating Firmware From GUI](https://docs.sparkfun.com/SparkFun_RTK_Everywhere_Firmware/firmware_update_esp32/#updating-firmware-using-the-uploader-gui).
* **/u-blox_Update_GUI** - A python and Windows executable GUI for updating the firmware on the u-blox modules within the RTK device (ZED-F9x and NEO-D9S primarily but all u-blox GNSS products are supported). See [Updating u-blox Firmware](https://docs.sparkfun.com/SparkFun_RTK_Everywhere_Firmware/firmware_update_ublox/).
* **/ZED Firmware** - Copies of Binaries from u-blox for loading onto ZED-F9x

License Information
-------------------

This product is _**open source**_!  Please see the [LICENSE.md](./LICENSE.md) for more details.

Please use, reuse, and modify these files as you see fit. Please maintain attribution to SparkFun Electronics and release anything derivative under the same license.

Distributed as-is; no warranty is given.

- Your friends at SparkFun.
