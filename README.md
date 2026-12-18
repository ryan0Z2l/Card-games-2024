# 🐑 C++-Card-Games-2024 — *Sheep Card Game*

## 🎮 Overview
**C++-Card-Games-2024** is a **single-player card game** written in C++.  
Your mission is simple but challenging: **gather 1000 sheep** on your field within **3 rounds** to win!  

At the start, you’ll receive **5 functional cards**.  
Each card has a unique effect that can **increase or decrease** your total number of sheep.  
Strategically use your cards to reach the goal before time runs out!

---

## 🧩 How to Play
1. **Start the Game**  
   You begin with **5 cards** in your hand.

2. **Play a Card**  
   - Click a card using your **mouse** to play it.  
   - Each card triggers a special effect that modifies your sheep count.

3. **Draw a New Card**  
   After you play one card, you **draw another** from the deck.  
   Continue until the deck is empty.

4. **End of Round**  
   When the **deck is exhausted**, a new **round** begins.

5. **Win Condition**  
   🏆 If your total sheep count reaches **1000 or more** within 3 rounds → **You Win!**

6. **Lose Condition**  
   💀 If after 3 rounds your sheep count is still **below 1000**, the game ends in defeat.

---

## ✨ Game Features
- 🐏 **Goal-Oriented Gameplay:** Reach 1000 sheep before the third round ends.  
- 🎴 **Unique Function Cards:** Each card has different effects that can help or hinder you.  
- 🧠 **Strategic Choices:** Decide carefully which cards to play and when.  
- 🖱️ **Mouse-Based Controls:** Simple and intuitive card selection using mouse clicks.

---

## 🛠️ Tech
- **C++17** with the **Allegro 5** game library (graphics, fonts, audio) and **algif5** for animated GIFs
- Card logic split into classes: `Deck` and `SheepCard` for the cards and their effects, `DataCenter` for shared game state
- Event-driven game loop with scene handling in `GameWindow`

## 🔧 Build (Windows)
1. Install [MinGW-w64](https://www.mingw-w64.org/) (g++ with C++17).
2. The Windows Allegro 5 headers and libraries are in `allegro/`; link `allegro_monolith-5.2` and copy `allegro_monolith-5.2.dll` next to the executable.
3. Compile the sources in `CardGame/` together with `algif5/src/*.cpp`, then run the game from inside `CardGame/` so the assets load.

> The compiler toolchain that used to be committed here was removed to keep the repository small.

