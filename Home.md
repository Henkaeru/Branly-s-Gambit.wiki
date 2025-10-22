# Branly’s Gambit

*A local 2-player turn-based fighting game prototype inspired by Pokémon battles, built with Python and Pygame.*

---

## Overview

**Branly’s Gambit** is a proof-of-concept (POC) designed to demonstrate a local turn-based battle system built with Python and `pygame`.  
It focuses on clean structure, modular code, and gameplay clarity — built to be expanded later into a complete demo.

Players select characters, take turns using moves, and manage charge and status effects in a strategic duel.

---

## Quick Navigation

- [Game Overview](Game-Overview)
- [Project Structure](Project-Structure)
- [Characters & Configuration](Characters-and-Configuration)
- [Battle System](Battle-System)
- [Attack Roll System](Attack-Roll-System)
- [Charge System](Charge-System)
- [Status Effects](Status-Effects)
- [Audio](Audio)
- [Parameters Menu](Parameters-Menu)
- [Technical Requirements](Technical-Requirements)

*(Links will work once those pages exist.)*

---

## Summary

| Component | Description |
|------------|-------------|
| **Gameplay** | 2-player local battle, menu-based turn system |
| **Combat** | Turn order, D20-based rolls, buffs/debuffs, charge mechanics |
| **Tech** | Python + `pygame` with modular classes (`Game`, `Menu`, etc.) |
| **Visuals** | Placeholder rectangles/text (no sprites yet) |
| **Audio** | Muted `pygame.mixer` structure, ready for sound integration |

---

## Running the Prototype

1. **Install dependencies:**
   ```bash
   pip install pygame
   ```

2. **Run the game:**
   ```bash
   python main.py
   ```

3. **Controls:**
   - Navigate menus: Arrow Keys  
   - Select / Confirm: Enter  

---

## Future Wiki Pages

You’ll find more details in these upcoming sections:

- [Game Overview](Game-Overview): gameplay flow and main loop  
- [Project Structure](Project-Structure): code organization  
- [Characters & Configuration](Characters-and-Configuration): move and character data  
- [Battle System](Battle-System): turn logic and combat formulae  
- [Attack Roll System](Attack-Roll-System): randomness and roll outcomes  
- [Charge System](Charge-System): special move mechanics  
- [Status Effects](Status-Effects): buffs, debuffs, and conditions  
- [Audio](Audio): sound hooks and file references  
- [Parameters Menu](Parameters-Menu): in-game settings  
- [Technical Requirements](Technical-Requirements): environment and libraries  

---

## Credits

**Branly’s Gambit**  
Prototype by *Keren Courtois*  
Concept inspired by classic turn-based RPGs such as *Pokémon* and *Eternal Sonata*.