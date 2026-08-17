# Sofle

- [Chinese](README.md)
- [English](README_EN.md)

## Update List

- 2024/12/21
  1. Added support for zmk-studio (just refresh the left hand to use).
- 2024/10/24
  1. Modified power supply mode to reduce power consumption.
  2. Fixed the automatic shut-off feature for RGB power supply.
- 2025/8/22
  1. update the soft off.When you press the keys Q, S and Z simultaneously and hold them for 2 seconds, the keyboard will enter a deep sleep state and cannot be awakened by pressing the keys. This function can be used when carrying it outside. The activation method is to press the reset switch once.
  2. This month, I also updated the ultra-thin versions of the corne and sofle cases. The frame and base plate have been thickened, and the opening of the reset switch has been adjusted, so that the reset switch can be easily pressed. At present, we are still conceptualizing how to design the shell with an inclined bracket.If you have carefully examined a PCB, you will notice that there are reserved interfaces for expansion IO. I wonder if anyone has been able to utilize them,I will try it！
  3. The GIF animations on the right-hand keyboard screen have been removed, which will significantly reduce the power consumption of the right-hand keyboard.
 
- 2026/8/16
  1. Ported the firmware to the official ZMK `main` branch (the future v0.4 line) and Zephyr 4.1. The build follows `zmkfirmware/zmk` directly and therefore receives new upstream changes whenever it is rebuilt.
  2. Two firmware sets are provided. In the dongle set, the USB dongle is the split central and both halves are BLE peripherals. In the no-dongle set, the left half is the USB/BLE central and the right half is its peripheral. The central device in either set hosts official ZMK Studio.
  3. Before changing sets or installing this firmware, flash the `settings_reset` image to every device that will participate. Then flash only the matching images from one set; do not mix dongle and no-dongle firmware. Old split bonds are not reusable across this migration.
  4. The previous Cormoran/DYA firmware and Studio extensions are no longer part of this build.

> If your  sofle was updated before 2025/8/22, please update to the latest firmware.
>

## Contact Me

For 3D printed model files or any issues and malfunctions with the keyboard, please contact [380465425@qq.com](mailto:380465425@qq.com)

## Sofle Keymap

![Sofle键位图](keymap-drawer/eyelash_sofle.svg)
