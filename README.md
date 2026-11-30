# 🎮 Rock-Paper-Scissors on ARM Cortex-A9 (DE1-SoC)
 
[![ARM Assembly](https://img.shields.io/badge/ARM-Assembly-0091BD?logo=arm&logoColor=white)](ROCK-PAPER-SCISSORS.s)
[![Board](https://img.shields.io/badge/Board-DE1--SoC-0071C5?logo=intel&logoColor=white)](https://cpulator.01xz.net/?sys=arm-de1soc)
[![Simulator](https://img.shields.io/badge/Simulator-CPUlator-orange)](https://cpulator.01xz.net/?sys=arm-de1soc)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
 
A rock-paper-scissors game written in **ARM assembly** for the **Intel (Altera) DE1-SoC** board (ARM Cortex-A9).
The player challenges a bot, and the whole game runs **bare-metal**: no operating system and no libraries, only direct memory-mapped access to the board's peripherals.
 
Developed for a university course at the University of Naples Parthenope.
 
<img width="619" height="821" alt="image" src="https://github.com/user-attachments/assets/99aa4d5a-84d4-49e7-908c-2124628dec26" />

 
## ✨ Features
 
- 🖥️ **VGA text output** for instructions, scores and total wins
- 🔢 **7-segment displays** showing both moves and the current score
- 🎚️ **Slide switches and push buttons** as input
- 🎲 **Pseudo-random bot moves** generated from the MPCore Private Timer
## 🕹️ How to play
 
1. Choose your move with a slide switch: **SW0** = 🪨 rock, **SW1** = 📄 paper, **SW2** = ✂️ scissors.
2. Press **KEY0** to confirm.
3. The bot picks its move. **HEX0** and **HEX1** show the two moves, **HEX2** and **HEX3** show the score.
4. Press **KEY1** to play the next round, **KEY2** to reset the game, or **KEY3** to start a new game after the final result.5. The first player to reach **3 points** wins the match 🏆. Total wins are shown on the VGA screen.
## 🤖 How the bot chooses its move
 
The program reads the Private Timer and keeps only the lowest 4 bits (values 0–15):
 
| Timer value | Bot move |
|---|---|
| 0–4 | 🪨 Rock |
| 5–9 | 📄 Paper |
| 10–14 | ✂️ Scissors |
| 15 | 🔁 Discarded, the timer is read again |
 
Discarding 15 gives each move exactly 5 values out of 15, so all three moves are equally likely.
 
## 🗺️ Memory map
 
| Peripheral | Address |
|---|---|
| 7-segment displays HEX3–HEX0 | `0xFF200020` |
| 7-segment displays HEX5–HEX4 | `0xFF200030` |
| Slide switches | `0xFF200040` |
| Push buttons | `0xFF200050` |
| MPCore Private Timer | `0xFFFEC600` |
| VGA character buffer | `0xC9000000` |
 
## 📁 Project structure
 
| File | Description |
|---|---|
| `ROCK-PAPER-SCISSORS.s` | Main program (game logic, input, displays, VGA output) |
| `vga_clear.c` | Prepares the VGA screen with a black background (run it first) |
| `LICENSE` | MIT license |
 
## ▶️ How to run
 
**Requirements:** [CPUlator](https://cpulator.01xz.net/?sys=arm-de1soc) (ARMv7 DE1-SoC system) or the Intel FPGA Monitor Program with the ARM GNU toolchain.
 
1. Load and run `vga_clear.c` to prepare the VGA screen.
2. Load `ROCK-PAPER-SCISSORS.s`, then compile, load and run it.
3. Play using the switches and push buttons as described above.
## 👤 Author
 
**Roberto Barra** – Computer Engineering graduate
[![GitHub](https://img.shields.io/badge/GitHub-Roby1702-181717?logo=github&logoColor=white)](https://github.com/Roby1702)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Roberto%20Barra-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/robertobarra/)
 
## 📄 License
 
This project is released under the MIT License. See [LICENSE](LICENSE) for details.
 
