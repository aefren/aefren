# Hi, I'm Alfred 👋

I'm a blind developer based in **Japan**.
I build tools that make software — and especially video games — playable without sight,
working *with* AI as part of my daily workflow: I direct the architecture, the AI
accelerates the implementation, and everything gets verified by ear with a real screen
reader.

## What I work on

Screen-reader accessibility: game mods that narrate and sonify what's on screen, and
NVDA add-ons that extend how blind users perceive their computer.

## Experience

Every project starts from the same place: a real accessibility problem I face myself,
solved and shipped as working, released software.

### 🎮 [Fear & Hunger — Accessibility Mod](https://github.com/aefren/fear-and-hunger-accessibility)

- **Problem:** Fear & Hunger 1 (RPG Maker MV) was completely inaccessible to blind players.
- **What I did:** made it fully playable by ear — menu and dialogue narration through
  ARIA live regions, plus positional-audio "sonar" for doors, enemies, traps and items.
  JavaScript, no external TTS bridge needed.

### 🔊 [Hibiki](https://github.com/aefren/Hibiki)

- **Problem:** a screen reader tells you *what* a control is ("button", "link"…), but not
  *where* it is on the screen.
- **What I did:** NVDA add-on that replaces spoken role announcements with spatial 3D
  audio cues positioned where each control actually is, giving blind users a sense of the
  screen's layout. Python, 40+ control types, fully customizable sounds.

### 💡 [Fotófono](https://github.com/aefren/fotofono)

- **Problem:** a blind person often needs to know whether a light is on or off, and
  existing detector apps offer little control over how detection works.
- **What I did:** Android app that turns ambient light into sound, built around user
  customization — adjustable sensitivity, beep interval and exposure lock, so each user
  can tune detection to their own environment. Java, Camera2, fully on-device.

## Toolbox

JavaScript · Python · Java — NVDA add-on API, RPG Maker MV / NW.js,
Android (Camera2, AudioTrack), positional audio design.

## Languages

🇬🇧 English · 🇪🇸 Spanish · 🇯🇵 Japanese (learning)
