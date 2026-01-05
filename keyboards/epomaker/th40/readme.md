# EPOMAKER TH40

A customizable 40-key keyboard.

* Keyboard Maintainer: [EPOMAKER](https://github.com/Epomaker)
* Hardware Supported: EPOMAKER TH40 PCB with es32fs026 microcontroller

Building the Firmware
--------------------

It is recommended to use the `qmk` command-line tool to compile the firmware as it correctly sets up the build environment for you.

Compile the firmware with this command:

    qmk compile -kb epomaker/th40 -km default

Flashing the Firmware
---------------------

The TH40 uses a drag-and-drop bootloader. To flash the firmware:

1.  Compile the firmware. The compiled file will be located at `.build/epomaker_th40_default.bin`.
2.  Put the keyboard into bootloader mode (see below).
3.  A new USB mass storage device will appear on your computer with a name like "QMK-FIRMWARE".
4.  Copy the compiled `.build/epomaker_th40_default.bin` file to this USB device.
5.  The keyboard will automatically reset and begin using the new firmware.

See the [build environment setup](https://docs.qmk.fm/#/getting_started_build_tools) and the [make instructions](https://docs.qmk.fm/#/getting_started_make_guide) for more information. Brand new to QMK? Start with our [Complete Newbs Guide](https://docs.qmk.fm/#/newbs).

## Bootloader

Enter the bootloader in one of the following ways:

*   **Physical Reset Button**: Briefly press the button on the back of the PCB.
*   **Bootmagic Reset**: Hold down the key at `(0,0)` in the matrix (the `Tab` key in the default layout) and plug in the keyboard.
*   **Keycode Combination**: Assign the `RESET` keycode to a key in your keymap. To enter the bootloader with this key, press the key assigned to the `RESET` keycode, then immediately hold the key at `(0,0)`.
