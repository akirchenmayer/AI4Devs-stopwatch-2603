# Stopwatch & Countdown Timer – Interactive Web App

## Persona
Take on the role of an **experienced front-end developer** who prioritizes semantic HTML, vanilla JavaScript, and responsive UX design.

---

## Context
I'm building a **unified stopwatch & countdown timer** as a single-page web application. The user selects between Stopwatch and Countdown mode via a toggle or buttons, and both share the same display and control interface.
Use index.html and script.js in the ../template folder as seed.
---

## Visual Design Reference
The app should follow this **bold, minimalist design**:
- **Display area:** Large light blue/lavender rounded box with thick dark border
  - Big, bold monospace numbers: `HH:MM:SS` format
  - Small milliseconds/centiseconds indicator in bottom-right corner (`000`)
- **Control buttons:** Two large, prominent rounded boxes side-by-side
  - **Left button (Green):** "Start" action – bright lime green (`#00FF00` or similar)
  - **Right button (Red):** "Clear" action – bright red (`#FF0000` or similar)
  - Thick dark borders matching the display box
  - Bold, readable black text
- **Overall aesthetic:** High contrast, bold geometry, arcade/retro-modern vibe
- **Light/clean background:** White or very light gray

---

## Desired Outcome
A fully functional web page where:

### UI Structure
1. **Mode Selector** – Toggle or two buttons (Stopwatch / Countdown) to switch modes
2. **Display** – Large, readable digital time display (HH:MM:SS + milliseconds), styled as shown in the reference image
3. **Countdown-Specific Controls:**
   - Preset quick-start buttons: **1 min**, **5 min**, **10 min**
   - Custom time input field (HH:MM:SS format) to set arbitrary countdown duration
4. **Shared Controls:**
   - **Start button** (Green) – Start/Resume the timer
   - **Clear/Reset button** (Red) – Stop and reset to 00:00:00
5. **Visual Feedback** – Clear indication of which mode is active

### Behavior
- **Stopwatch mode:** Elapsed time counts up from 00:00:00; Start/Clear control playback
- **Countdown mode:** 
  - User sets time via preset buttons OR custom input field
  - Time counts down to 00:00:00
  - Optional: Visual/audio alert when countdown reaches zero
  - Preset buttons instantly set the countdown (overwriting previous value)
  - Custom input allows any HH:MM:SS value
- **Switching modes:** Reset timer when user switches between Stopwatch and Countdown
- Real-time updates with no page refresh
- Responsive design (works on mobile, tablet, desktop)

---

## Technical Constraints
- **Vanilla HTML, CSS, and JavaScript only** (no jQuery, React, or external libraries)
- **Semantic HTML** (proper use of `<button>`, `<input>`, `<div>` roles)
- **No build tools required** – single HTML file with inline `<style>` and `<script>`
- Works in modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile responsive (min 320px viewport)

---

## Tone + Style
- Write **clear, well-commented code** with descriptive variable names
- Follow **semantic HTML best practices**
- Use **vanilla JavaScript only** with proper event listeners
- Include **meaningful comments** explaining timer logic
- Make it **visually bold and minimalist** matching the reference image:
  - High contrast (bright colors, thick borders)
  - Large, readable monospace font for timer
  - Rounded corners on boxes (20-30px border-radius)
  - Thick dark borders (3-5px)
  - Generous spacing and padding
- Color scheme:
  - Display box background: Light blue/lavender (`#E8EEFF` or `#F0F2FF`)
  - Start button: Bright green (`#00FF00` or `#00DD00`)
  - Clear button: Bright red (`#FF0000` or `#FF3333`)
  - Borders: Dark gray/black (`#1A1A1A` or `#000000`)
  - Text: Black or dark gray on light backgrounds

---

## Output Format
Provide production-ready code **ready to open and run immediately**:
- Single `index.html` file with embedded `<style>` and `<script>`
- No external dependencies or build steps
- Code must be clean, functional, and pass all use cases:
  - ✅ Stopwatch counts up correctly
  - ✅ Countdown counts down correctly
  - ✅ Preset buttons set countdown to 1/5/10 minutes
  - ✅ Custom input accepts HH:MM:SS and sets countdown
  - ✅ Mode switching resets the timer
  - ✅ Start button works in both modes
  - ✅ Clear button resets in both modes
  - ✅ Responsive on mobile and desktop
  - ✅ Matches the bold, minimalist visual design
