# 3v3 Arena — Prototype

A browser-based third-person 3v3 arena prototype built with Three.js.

## Run
Open `index.html` in a modern browser, or publish the repository with GitHub Pages. Three.js loads from jsDelivr, so an internet connection is required.

## Controls
- WASD / arrow keys: move
- Mouse drag: rotate camera
- Left mouse: fire
- Hold right mouse: aim down sights
- R: reload
- F: melee
- Q / E: two normal skills
- T: ultimate

## Current prototype
- Rectangular cover-based arena
- Local 3v3 match simulation with AI-controlled teammates and opponents
- BO5 round flow; first team to win 3 rounds wins
- Re-select equipment between rounds
- Fixed energy-orb spawn points; orbs respawn after collection
- Player-only ultimate charge from collected orbs and final blows
- Ultimate charge is retained on death and resets to zero when activated
- Ultimate has a 0.5 second prototype wind-up; movement remains available, but attacks and normal skills are disabled during the wind-up, and the cast cannot be interrupted

## Important limitations
This is a local playable prototype, not online multiplayer. Real 3v3 matchmaking and synchronization require a game server and networking layer. Equipment prices, weapon values, AI behavior, and placeholder character skills are provisional and should be balanced during development.
