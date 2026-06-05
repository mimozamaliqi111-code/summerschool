# Sports Game Website - SPEC.md

## 1. Project Overview
- **Project name**: SportsMania Arena
- **Type**: Interactive game/website
- **Core functionality**: A fun, interactive volleyball game with colorful visuals and engaging gameplay
- **Target users**: Casual gamers, sports enthusiasts

## 2. UI/UX Specification

### Layout Structure
- **Header**: Logo + game title, score display
- **Main area**: Game canvas (volleyball court)
- **Footer**: Controls hint + restart button

### Visual Design
- **Color Palette**:
  - Background: `#1a1a2e` (deep navy)
  - Court: `#e94560` (vibrant coral red)
  - Net: `#ffffff` (white)
  - Ball: `#ffd700` (gold)
  - Player 1: `#00d9ff` (cyan)
  - Player 2: `#ff6b35` (orange)
  - Text: `#ffffff` (white)
  - Accent: `#7b2cbf` (purple)

- **Typography**:
  - Title: "Bangers", cursive (Google Fonts) - 48px
  - Body: "Poppins", sans-serif - 16px

- **Visual Effects**:
  - Ball trail effect
  - Bounce animation on score
  - Particle burst on point
  - Glowing player indicators

### Components
- Game canvas (600x400px)
- Score display (large, centered)
- Player avatars (circles with glow)
- Animated volleyball
- Power-up indicators

## 3. Functionality Specification

### Core Features
1. **Two-player volleyball game**
   - Player 1: Arrow keys (left side)
   - Player 2: W/A/S/D keys (right side)
   - Space to jump/swing

2. **Physics**
   - Ball bounces off walls and net
   - Gravity affects ball and players
   - Ball collision with ground = point

3. **Scoring**
   - Ball touches ground on opponent's side = 1 point
   - First to 11 points wins
   - Win celebration animation

4. **Visual Feedback**
   - Screen shake on strong hits
   - Sparkles on successful serve
   - Victory confetti

## 4. Acceptance Criteria
- [x] Game loads without errors
- [x] Both players can move independently
- [x] Ball physics work realistically
- [x] Scoring system functions correctly
- [x] Win condition triggers celebration
- [x] Restart button works
- [x] All animations are smooth (60fps)
