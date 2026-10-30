The Yonju firmware is a fork of [vial-qmk](https://github.com/vial-kb/vial-qmk). To build it, run `make yonju:vial`. The following sections explain the changes made from vial-qmk.

## Features from Nanaju

The Yonju firmware is directly derived from the [Nanaju](https://www.etsy.com/listing/4513075235/pc-keyboard-nanaju) firmware. Therefore, the repository is the same as that for the Nanaju firmware, but the branch is named “yonju.” The repository: https://github.com/hajimen/nanaju-vial-qmk/tree/yonju

## One-Shot Layer Key Behavior

In QMK or vial-qmk, it is problematic to activate a layer via a One Shot Layer key when pressing an arrow key. This is because One Shot mode does not support the “hold down the key” action.

Yonju’s firmware modifies this behavior, allowing you to hold down the key even in One Shot mode. When entering a shortcut using the Globe key on a Mac, press the Globe key once in One Shot mode, then immediately press the corresponding Latin character.

## Support for the Mac's Do Not Disturb Key

The code related to the Mac's Do Not Disturb key (Sleep Mode) does not exist in the original fork.

In Yonju and Nanaju, I have modified the USB HID report descriptor in EXTRAKEY's System Control, mimicking the implementation of the Logitech MX KEYS MINI for Mac. There are also changes related to report generation and the addition of a new Usage (SYSTEM_DO_NOT_DISTURB). The internal QMK codename is `KC_SYSTEM_DO_NOT_DISTURB`, and the value is `0x00C4`. When assigning Do Not Disturb in Vial, please set the string to this value.

## Support for the Mac Globe Key

The Usage for the Mac Globe key is defined in the source code as `AC_NEXT_KEYBOARD_LAYOUT_SELECT`. However, since there is no corresponding internal code in QMK, we have added it with the name `KC_GLOBE` and the value `0x00C3`. When assigning the Globe key in Vial, please set the string to this value.

The Mac Globe key supports keyboard shortcuts such as Globe Key + H (Show Desktop). However, these shortcuts will not be recognized unless the USB endpoint used to report character keys is set to “Consumer Control.” Implementations that use the 6KRO (boot protocol) USB endpoint to report “Consumer Control” are rare and may cause issues with certain KVM switches.

For this reason, when the report protocol is set via a SetProtocol request (as is the case with macOS), NKRO is enabled; reporting via the 6KRO USB endpoint is disabled, and NKRO reports are sent via the same USB endpoint as Consumer Control. We are banking on the assumption that KVM switches that go to the trouble of issuing a SetProtocol request will not experience issues with NKRO.

On KVM switches that do not send a SetProtocol request, the system operates in 6KRO mode, so the globe key keyboard shortcut will not work. To enable NKRO, assign a key such as `MAGIC_HOST_NKRO` in Vial and press it. However, please note that your KVM switch may not support NKRO.

Windows does not send SetProtocol requests, so it operates in 6KRO mode. To enable NKRO, assign a key such as `MAGIC_HOST_NKRO` in Vial and press it.

![NKRO](https://github.com/user-attachments/assets/f890ce90-e11b-4fdb-838c-07a04681f1c6)

## Firmware for KVM Switches

Some KVM switches (such as TES Smart) experience issues when the Raw HID USB endpoint used by VIA or Vial is present. For this reason, we provide firmware for KVM switches with Raw HID disabled. When building, please edit `keyboards/yonju/rukes.mk`. Additionally, within the codebase, firmware intended for KVM switches is identified by the absence of the `RAW_ENABLE` macro.

Since Vial cannot be used with KVM switch firmware, mouse keys, NKRO, joystick buttons, Mac Globe key keyboard shortcuts, and other features will also be unavailable.

## Joystick Buttons

The joystick will not be recognized by macOS unless a dedicated USB endpoint is assigned to it. For this reason, `JOYSTICK_SHARED_EP` has been undefined in `keyboards/yonju/config.h`. Due to this change, the code for the USB HID report descriptor has been moved.

## One-Shot Layer Key Behavior

In QMK or vial-qmk, it can be problematic to activate a layer via a One-Shot Layer key when pressing an arrow key. This is because the One-Shot mode does not support the “hold down the key” action.

Yonju’s firmware modifies this behavior, allowing you to hold down a key even in One Shot mode. When entering a shortcut using the Globe key on a Mac, press the Globe key in One Shot mode, then immediately press the corresponding Latin character.
