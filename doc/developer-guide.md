# Immortal - Developer Guide

![JavaScript](https://img.shields.io/badge/javascript-ES6-f7df1e?style=flat-square&logo=javascript&logoColor=black)

This document serves as a **guide for new developers** or designers on how to work with the Immortal project.
Includes instructions for running locally, editing data/maps, and accelerating development with debug tools


## 1. Requirements 🛠️
- **2+ GB RAM** recommended
- **Browser:** Modern ES6+ compatible (Chrome, Edge, Firefox)
- **JavaScript:** Enabled
- **Storage:** LocalStorage / IndexedDB / SessionStorage
- **Tiled:** Map editor for collision maps
- **Python:** Optional, for running local server

## 6. Running the Python Server 🐍
Although the game can run directly in the browser, some features work better when served via a local server. Python is used for this purpose.

**To start the server:**
```bash
cd Immortal
py server.py
```

## 2. Project structure
- /src/core – Engine (loop, security, game, utils),
- /src/logic - Logic (collision, movement, combat),
- /src/event - Control (keyboard, gamepad, input),
- src/dev - Debug Tools,
- /src/map - JSON Collision Map,
- /src/data – JS files (Files store data in LocalStorage SessionStorage and IndexedDB)

## 3. Editing the map (collisionMap.js)
- Open your map file (`.tmx`, `.tmj`, or `.js`) in **Tiled**.
- Add or modify **tilesets** as needed.
- Edit the map and **export/save** it as a `.js` file.
- Manually copy the generated `.js` into the `collisionMap.js` file in your project.

## 4. Saving/Loading Data
- Data is stored in **Local Storage**
- It is stored: UI state, player/enemy position, HP, gold, error logs, username, items

#### 💾 Saving:
```javascript
localStorage.setItem("PlayerPos", JSON.stringify(ourPlayer));
```

#### 🔄 Loading:
```javascript
let savedPlayer = JSON.parse(localStorage.getItem("PlayerPos"));
ourPlayer.x = savedPlayer.x;
ourPlayer.y = savedPlayer.y;
```

#### What does ourPlayer contain:
- Creating ourPlayer in config.js

```javascript
window.ourPlayer = {
    x: 335,
    y: 2990,
    width: 105,
    height: 50,
    speedMultiplier: 1.5,
    playerId: document.getElementById("player")
};
```

## 5. Debug
- Game development is proceeding with debug tools.

#### F3 - Debug Mode
- Enables debug functions that speed up development

#### F2 - Deletes all stored data
```javascript
indexedDB.deleteDatabase("DataDB");
console.clear();
localStorage.clear();
sessionStorage.clear();
location.reload();
```

#### F1 - Run Full E2E Test
- Executes all main game functions and scenarios automatically
