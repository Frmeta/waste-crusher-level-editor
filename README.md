# Waste Crusher Level Editor

Demo: [https://bgdjam.netlify.app/](https://bgdjam.netlify.app/)

This repo is a self-contained level design and playtest prototype for my BGDJam 2026 submission, [Waste Crusher](https://redorange.itch.io/waste-crusher). The goal is to speed up level creation by combining a quick editor and an instant play mode in one screen, so I can test puzzle ideas without rebuilding the main game.

## Inside index.html

1. Dual workflow in one page:
- Play Mode to test a level from a level code. Here, inventory is finite and placed blocks are consumed.
<br>

![Play Mode](play.png)

- Edit Level mode to build a layout and generate a reusable level code. Here, inventory acts like infinite templates and blocks can be cloned.
<br>

![Edit Mode](edit.png)


2. Controls:
- Left-click: pick up & drop
- Right-click/Space: rotate
- Middle-click/C while dragging: compress 


3. Level code import and export:
- Generate and copy level code from the editor
- Load a level from a text code string