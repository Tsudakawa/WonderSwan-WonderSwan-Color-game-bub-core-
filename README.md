<div align="center">

# Game Bub WonderSwan Core

**WonderSwan and WonderSwan Color on the Game Bub**

A port of the original MiSTer core created by Robert Peip (FPGAzumSpass) and contributors. Ported to Game Bub by Toady M
AI was used for certain areas of this port and for test case automation and smoke testing.

The original core is licensed GPL-2.0. Please follow it if you redistribute this.

![Game Bub](https://img.shields.io/badge/Game%20Bub-revision%204-6f42c1)
![Firmware](https://img.shields.io/badge/firmware-1.1.0--beta.4%2B-2ea44f)
![Systems](https://img.shields.io/badge/systems-WonderSwan%20%7C%20WonderSwan%20Color-0969da)
![License](https://img.shields.io/badge/license-GPL--2.0-lightgrey)

**Version [version number]**

[What's new](#whats-new) · [Features](#features) · [Limitations](#limitations) · [Settings](#settings) · [Controls](#controls) · [Install](#installation) · [Credits](#credits-and-license)

</div>

---

## Features

- **Both consoles.** Plays WonderSwan (mono) and WonderSwan Color games. The mode is picked automatically, or you can force mono or color in the menu.
- **Game files.** Loads `.ws` and `.wsc` files, up to 16 MiB.
- **Accurate timing.** The machine runs at about 75.47 frames per second and the Game Bubs screen refreshes at 75hz. This is VERY CLOSE to the original. As far as handheld FPGA devices go, Gamebub will be the first to get this close. 
- **Portrait games.** Shown upright by default, or turned as the machine draws them (Tate) for playing with the device on its side. You can turn the controls with the screen or leave them alone.
- **Scaling and filters.** 1x, 2x, 3x, and two fullscreen modes (one fills the height and may crop the sides, the other shows the whole game). Optional smoothing, scanlines, an LCD grid, and gray, green or sepia tints. The filters apply at 2x scale and larger.
- **Audio.** Adjustable volume boost, from 2x to 16x.
- **Saves.** Cartridge SRAM (`.sav`) and EEPROM (`.eep`) saves, like the original cartridges.
- **Real-time clock and save types.** Handled per game, from each game's header.
- **Turbo.** Removes the CPU's wait cycles. It is on by default and can be turned off.

ccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc
