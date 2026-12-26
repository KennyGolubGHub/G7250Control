# G7250 Control

Windows panel for the Xiegu G7250. USB CI-V runs the VFO, mode, meters, and PTT. The spectrum is the radio's wfview scope.

This repository publishes the installer. It does not contain source code.

## Install

1. Open the [latest release](https://github.com/KennyGolubGHub/G7250Control/releases/latest) and download `G7250Control-Setup.exe`.
2. Run it. Windows does not ask for an administrator password.
3. The program is installed for the current user, with a Start menu shortcut.

The setup does not write a COM port, a network address, a password, memories, or window positions. Set those in the program after it is installed.

## License

The first time the program opens, enter a call sign and an email address and choose Start one month. That month runs from that day.

A license key is made for one call sign and one email address. It sets one month, one year, or lifetime, counted from the day the key was made. Paste it on the first window, or later under Help, then License. A key works only for that call sign and email.

## Radio

Install the CH342 USB driver and connect the control head. On the radio, set SYSTEM, NETWORK, MODE to wfview and leave the port at 50001. Enter that user and password in the program. Baud is usually 115200. Leave CI-V on Auto unless an address has been set.
