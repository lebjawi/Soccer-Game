# ⚽ Soccer League – Retro-Inspired Pixel Soccer Game

A retro-style top-down soccer game inspired by classic Nokia 1200 mobile games, reimagined using modern programming principles and architecture.

---

## 🎨 How to Design This Game

To build this game with a modern language (JavaScript/TypeScript, Python, C#, etc.), follow this step-by-step design approach:

### ✅ Step 1: Setup Project Structure

- Create modular files for core entities: `Player`, `Ball`, `Team`, `Match`, `TournamentManager`, `GameUI`.
- Choose a rendering method: HTML5 Canvas (JS/TS), Pygame (Python), Unity (C#), or Godot (GDScript).

### ✅ Step 2: Implement Game Engine

- Use an **Entity-Component** or **OOP model**.
- Ball should use the **Observer pattern** to notify nearby players.
- Match logic should simulate 90 minutes with a countdown or progress bar.
- Use finite state machines for game states: Menu → Match → Result → Tournament → Game Over.

### ✅ Step 3: Design AI System (optional)

- Basic rule-based AI with perception (ball distance, teammate positions).
- Implement simple tactics like “pass to closest” or “shoot near goal”.

### ✅ Step 4: Handle Input

- Map keys/buttons to classic mobile controls (2/4/6/8/5/1/3).
- Use on-screen buttons for mobile/touch support.

### ✅ Step 5: Add Tournament Logic

- Support team selection, difficulty settings, group stages, knockouts, and finals.
- Save high scores locally (browser localStorage or file-based depending on platform).

---

## 📘 Game Manual (English Only)

**Title:** Soccer League  
**Genre:** Top-down pixel-art soccer simulation  
**Inspired by:** Nokia 1200 mobile game

### 🏁 Game Modes

- Tournament format:
  - Group stage
  - Quarter-finals
  - Semi-finals
  - Final

### ⚙️ Pre-Match Options

- **Choose Your Team**: Select from 4 different groups of national teams.
- **Set Difficulty**:
  - Easy
  - Medium
  - Hard

### 🎮 In-Game Controls

| Action        | Key/Button |
|---------------|------------|
| Move Up       | 2          |
| Move Down     | 8          |
| Move Left     | 4          |
| Move Right    | 6          |
| Pass / Tackle | 5          |
| Long Pass     | 1          |
| Shoot         | 3          |

- The ball sticks to your player’s feet when close.
- Shooting zooms in on goal with animated outcome.

### ⚽ Goal Outcomes

- **Goal!** → Score increases and match resets.
- **Shot Saved!** → Display message and resume play.

### 🕒 Match Timer

- Simulated 90 minutes with real-time or accelerated counter.

### 🏆 Post-Match

- After winning the tournament:
  - Display: “Congratulations!”
  - Prompt to enter your name in the High Score list.

---

## 🏗️ Game Architecture

### 🎯 Core Components

- `Player`: Handles movement, ball interaction, and actions (pass, shoot, tackle).
- `Ball`: Tracks position and motion, triggers events on interaction.
- `Team`: Manages player group, strategy, and ball control.
- `MatchManager`: Controls gameplay loop, match state, score tracking, and time.
- `TournamentManager`: Handles group stage logic and knockout rounds.
- `HighScoreManager`: Saves and displays leaderboard entries.

### 🧠 AI (Optional for Solo Play)

- Rule-based decisions (pass, shoot, defend)
- Uses proximity to ball and teammate locations
- Simple positioning logic (chase ball, hold position)

### 🖥️ UI / State Flow

- `MenuScreen` → Team & Difficulty Selection
- `MatchScreen` → Field, players, score, timer
- `ResultScreen` → Post-match messages
- `TournamentScreen` → Bracket view and progress
- `HighScoreScreen` → User input and display

### 🔁 Game Loop States

1. **Main Menu**
2. **Match Start**
3. **In Progress (90 mins)**
4. **Goal or Save**
5. **Next Round / Tournament Result**
6. **Game Over / High Score**

### 🗂 Suggested File Structure

/src
/engine
- MatchManager.js
- TournamentManager.js
- Ball.js
- Player.js
- Team.js
/ui
- Menu.js
- Scoreboard.js
- HighScore.js
/assets
- sprites/
- sounds/
main.js
index.html


---

## 🛠️ Recommended Tech Stack

- **Browser-Based**: HTML5 Canvas + JavaScript/TypeScript
- **Desktop App**: Python (Pygame), C# (Unity), Java (LibGDX)
- **Mobile Port**: React Native + Expo, or Godot

---

## ✨ Extra Ideas

- Add crowd sound effects for goals
- Let users unlock secret teams
- Add instant replays for shots

---

## 📄 License

MIT License. Free to modify, remix, and score some goals! ⚽🔥
