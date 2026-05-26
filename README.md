# Game Template (AI Modular Architecture)

## 📌 Purpose
This project is a minimal HTML/JS game architecture designed for:
- modular development
- AI-assisted coding
- easy expansion into a full game

---

## 🧠 Recommended AI usage

You can assign different AI tools to different roles:

### 1. Logic AI (Core Systems)
Use for:
- combat mechanics
- game rules
- state transitions

Examples:
- ChatGPT / Claude / Gemini

---

### 2. UI AI
Use for:
- HTML layout
- interface design
- animations

Best for:
- ChatGPT (frontend prompts)
- design-focused AI tools

---

### 3. Balancing / Game Design AI
Use for:
- stats balancing
- progression systems
- economy tuning

---

## ⚙️ Core Game Functions

### engine.js
- runs main game loop
- handles update/render cycle

### state.js
- stores all game data
- player/enemy/world state

### combat.js
- battle logic
- damage calculations

### ui.js
- renders game to HTML
- updates DOM

### ai.js
- optional AI behaviors
- enemy logic or simulation

---

## 🔁 Basic Flow

INPUT → ENGINE → STATE → SYSTEMS → UI → LOOP

---

## 🚀 Goal
Keep each system independent so AI tools can work on modules separately without breaking the whole game.
