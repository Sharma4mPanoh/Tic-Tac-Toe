# Tic Tac Toe — HTML (Single File)

A lightweight, accessible Tic Tac Toe you can host on GitHub Pages. Features:

- **Black background**, centered heading  
- **Start / Pause / Stop** controls  
- **Play vs Computer** (unbeatable AI using Minimax) **or** **Two Players**  
- **Choose X or O** (affects who starts when vs CPU)  
- **Alternate first move** (optional)  
- **Keyboard play**: keys **1–9** place marks  
- **Scoreboard** with **Reset Score**  
- **Accessible**: ARIA live region, focus states, high contrast  
- **Settings persist** with `localStorage`  

## Quick Start

1. Create a repo, e.g. `tic-tac-toe`.
2. Add `index.html` (from this project root).
3. **GitHub Pages** → Settings → Pages → Source: `main` → Root.  
4. Open the Pages URL to play.

## How to Play

- Select **Mode** (`Play vs Computer` or `Two Players`) and pick **X/O**.  
- Press **Start**.  
- Click on a cell (or press **1–9**) to place your mark.  
- Use **Pause** to freeze input and **Stop** to end the round.  
- Use **Reset Score** to clear the scoreboard.

## Controls & Shortcuts

- **1–9** → place mark (layout left-to-right, top-to-bottom).  
- **Enter** on a cell (when prompted) → starts a new round if stopped.  
- Buttons are reachable via **Tab**; cells show focus rings.

## Project Structure

Single file deployment:

