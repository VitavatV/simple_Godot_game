# Simple 3D Board Game - Game Plan

## Game Overview
A 3D educational board game where players answer questions to progress around a game board. The game features a hybrid visual style combining vibrant green accents with selective neon effects on key interactive elements, optimized for outdoor daylight viewing on large displays.

## Core Features

### 1. Lobby System
- Players enter their name in the lobby screen before starting
- Clean, intuitive interface with green and white styling
- Seamless transition to the game board

### 2. Robot Player
- Single robot character that navigates around the board
- Cute, kid-friendly design with green and white colors
- Smooth animated movements for enhanced visual appeal
- Subtle glow effects on eyes for character charm

### 3. Game Board
- **32 positions** arranged in a **perfect circle** with **equal angular spacing** (11.25° between positions)
- **Center feature**: **Enlarged manufacturing facility** with robot arm, conveyor belt, and storage boxes (scaled 1.5-2x larger for visual balance)
- **Background**: Visible buildings and structures creating an industrial cityscape behind the board
- **Left and right sides**: Trees and natural scenery for outdoor atmosphere
- Complete circuit layout that returns to the start position after position 31 (GOAL)

### 4. Question & Dice Mechanics

**Question Flow:**
- Random questions are presented to the player before each dice roll
- **Correct answer**: Player rolls **2 dice** for maximum movement (2-12 spaces total)
- **Incorrect answer**: Player rolls **1 die** for reduced movement (1-6 spaces)
- Robot moves forward based on the total dice score

**Dice Display:**
- Dice appear prominently in the **middle of the screen** during rolls
- **Complete dice faces**: Proper dot arrangements for each number
  - Face 1: 1 dot (center)
  - Face 2: 2 dots (diagonal corners)
  - Face 3: 3 dots (diagonal line)
  - Face 4: 4 dots (four corners)
  - Face 5: 5 dots (four corners + center)
  - Face 6: 6 dots (two columns of 3)
- **Visual effects**: 
  - Base color: White with vibrant green accent glow
  - Subtle green neon glow effect during rolling animation
  - Glow intensity increases while rolling, fades when stopped
- **Animation**: Smooth 3D rotation with realistic physics
- **Sound**: Rolling sound effect synchronized with animation

### 5. Movement System
- Robot moves the number of steps equal to the dice roll total
- Smooth, animated movement between positions with arc trajectory
- Real-time position tracking displayed in the game HUD (e.g., "Position: 15 / 31")
- Visual feedback for each step with subtle sound effects

### 6. Win Condition
- Player wins upon reaching **Position 31 (GOAL)**, completing the full circuit
- Winner screen displays with:
  - Congratulatory message showing player's name
  - Celebration animation effects
  - "Return to Lobby" button to start a new game

---

## Visual Style Guide

### Theme
- **Primary aesthetic**: Modern industrial meets outdoor daylight
- **Design philosophy**: High-contrast elements for outdoor visibility with selective neon accents for engagement

### Color Palette

**Main Colors:**
- **Vibrant Green**: #6EBE49 (Hex) / Pantone 360 C - Primary brand color
- **White**: #FFFFFF - Backgrounds, clean surfaces, dice base
- **Black**: #000000 - Text, outlines, dice dots
- **Taupe Gray**: #868589 - Secondary UI elements, shadows

**Accent Colors (Pastel):**
- Pastel Pink: #FFB3D9 - Board position highlights
- Pastel Blue: #A8D8EA - Board position highlights
- Pastel Yellow: #FFF4A3 - Board position highlights
- Pastel Purple: #C5B4E3 - Board position highlights

**Special Effects:**
- **Neon Green Glow**: Used selectively for:
  - Robot eyes (subtle)
  - Dice during rolling (moderate)
  - Interactive elements when active (subtle)
- Glow effects are tasteful and enhance visibility without overwhelming the daylight theme

### Environmental Design

**Background:**
- Sky blue gradient for daytime atmosphere
- Light fog for depth perception
- Bright, welcoming ambiance

**Ground:**
- Grass green texture (#6EBE49 or similar)
- Receives shadows from all 3D objects

**Center Manufacturing Facility:**
- Industrial robot arm (moving or static)
- Conveyor belt with boxes
- Storage crates and industrial elements
- Scaled appropriately to board size
- Green and gray color scheme

**Background Elements:**
- **Buildings**: Urban structures in the far background (3-5 buildings)
- **Trees**: Natural elements on left and right perimeters (6-8 trees total)
- Balanced composition between industrial and natural themes

### Geometry and Materials
- **Smooth edges** and **rounded corners** throughout all UI and 3D elements
- Modern, sleek appearance
- Moderate metallic materials on robot and facility
- Matte finish on most surfaces for daylight visibility

### Animations

**Robot:**
- Walking animation with bounce and rotation
- Idle animation with gentle swaying
- Celebration animation when reaching goal

**Dice:**
- Smooth 3D tumbling animation (rotation on multiple axes)
- 1.5 second roll duration
- Ease-out timing for natural deceleration
- Gentle bobbing when idle

**UI Transitions:**
- Fade in/out for modals (lobby → game → victory)
- Slide animations for panels
- All transitions under 500ms for responsiveness

### Audio

**Background Music:**
- Optional kid-friendly synthesized music
- Light, upbeat tempo
- Low volume, non-intrusive

**Sound Effects:**
- **Dice rolling**: Tumbling sound (realistic)
- **Correct answer**: Cheerful three-note chime (positive reinforcement)
- **Incorrect answer**: Gentle single-tone buzz (non-punishing)
- **Robot movement**: Soft mechanical stepping sounds
- **Victory celebration**: Triumphant fanfare
- **UI interactions**: Subtle click/tap sounds

**Audio Controls:**
- Mute/unmute toggle button (accessible at all times)
- Volume settings preserved across sessions
- All sounds respect mute setting

---

## Gameplay Environment (Real World)

### Display Requirements
- **Recommended**: LED TV with 75-inch screen
- **Brightness**: High brightness display (500+ nits) for outdoor visibility
- **Resolution**: 1080p minimum, 4K recommended
- **Refresh rate**: 60Hz or higher
- **Environment**: Designed for outdoor daylight conditions (playgrounds, events, educational settings)

### Visibility Optimization
- High-contrast color scheme (white/black/green)
- Large text and UI elements (optimized for distance viewing)
- Selective use of glow effects for key interactive moments
- Minimal reliance on subtle colors or gradients

### Recommended Setup
- Large screen for group viewing and interaction
- Well-lit outdoor or bright indoor environments
- Touch-enabled display (optional) for direct interaction
- Stable mounting to prevent screen shake during interaction
- Access to power source for continuous operation

---

## Game Development Environment

### Technology Stack
- **Framework**: Three.js (r128 or later) for 3D rendering
- **Platform**: Web-based (HTML5/JavaScript)
- **Browser Requirements**: Modern web browser with WebGL 1.0+ support
- **Audio**: Web Audio API for sound synthesis and playback
- **Deployment**: Single HTML file with embedded assets for portability

### Development Tools
- **Code Editor**: Any text editor or IDE (VS Code, Sublime, Notepad++)
- **Testing**: Modern web browser (Chrome, Firefox, or Edge recommended)
- **3D Modeling** (optional): Simple geometry created via Three.js primitives
- **Dependencies**: Three.js loaded via CDN (no local installation required)

### Design Considerations

**Performance:**
- Target 60fps rendering on mid-range hardware
- Optimized shadow mapping (2048x2048 resolution)
- Efficient geometry (use instancing if repeating elements)
- Minimal draw calls through object batching

**Accessibility:**
- **Input methods**: Mouse, touch, and keyboard support
- **Keyboard shortcuts**: Y/N for questions, Enter to start game
- **Text size**: Large fonts (22px+) for readability
- **Color contrast**: WCAG AA compliant for text elements

**Responsiveness:**
- Responsive layout adapts to different screen aspect ratios
- UI scales appropriately from mobile to large displays
- Camera automatically adjusts to board size

**Compatibility:**
- Chrome 90+ (recommended)
- Firefox 88+ (tested)
- Edge 90+ (tested)
- Safari 14+ (basic support, may have audio limitations)

---

## User Experience Messages

### Lobby Screen
- **Title**: "🤖 ROBOT GAME 🤖"
- **Input placeholder**: "Enter Your Name"
- **Button text**: "START GAME"
- **Validation message** (if name empty): "Please enter your name!"

### Game Screen (HUD)
- **Player name display**: "[Player Name]"
- **Position**: "Position: [X] / 31"
- **Last roll**: "Last Roll: [dice result or '-']"
- **Streak**: "Correct Streak: [number]"
- **Instructions** (bottom): "Answer questions to progress! Correct = 2 dice, Wrong = 1 die"

### Question Modal
- **Header**: "❓ Question ❓"
- **Question text**: "[Actual question from database]"
- **Button labels**: "YES" | "NO"

### Victory Screen
- **Header**: "🏆 WINNER! 🏆"
- **Message**: "[Player Name] completed the journey!"
- **Button text**: "RETURN TO LOBBY"

### Audio Control
- **Mute button** (toggle): 🔊 / 🔇
- **Position**: Top-right corner

---

## Game Flow Summary

1. **Lobby** → Player enters name → Clicks "Start Game"
2. **Game loads** → 3D board appears with robot at START position
3. **Question appears** → Player answers YES or NO
4. **Dice roll** → 2 dice (correct) or 1 die (incorrect) appear in center and roll
5. **Robot moves** → Animated movement to new position
6. **Repeat steps 3-5** → Until robot reaches Position 31 (GOAL)
7. **Victory** → Winner screen appears with celebration
8. **Return to lobby** → Player can play again

---

## Technical Notes

### Position Calculations
- Positions arranged using superellipse formula for rounded square
- Equal arc length between positions (not equal angle)
- Radius scaled for 32 positions to maintain visibility

### Dice Face Mapping
- Standard dice opposite faces sum to 7 (1-6, 2-5, 3-4)
- Dots positioned according to traditional dice layout
- Black dots on white faces with green glow outline

### Shadow System
- Directional light casts shadows from all objects
- Ground plane receives all shadows
- PCF soft shadows for natural appearance
- Shadow camera frustum covers entire board

### Camera Positioning
- Elevated angle (40-45 degrees from horizontal)
- Centered on board middle
- Distance adjusted to show all 32 positions
- Fixed camera (no user control) for simplicity