# Contributing to KytyPS5

Thanks for your interest in KytyPS5! This project is early-stage and the source code isn't public yet, but there are still meaningful ways to contribute.

## Ways to Help

### 1. Report Game Compatibility

The most valuable contribution right now is **testing games and reporting results**.

1. Download the [latest release](https://github.com/Nmzik/KytyPS5/releases)
2. Test your PS5 game dumps
3. Open a [bug report](https://github.com/Nmzik/KytyPS5/issues/new/choose) with:
   - Game title and PPSA ID (found in the game's metadata)
   - KytyPS5 version
   - Your system specs (CPU, GPU, RAM, OS)
   - Full log file (`_kyty.txt`)
   - Screenshots of any graphical issues

### 2. Update the Compatibility Database

The [`compatibility_db.json`](compatibility_db.json) tracks which games work. To add your test results:

1. Fork the repo
2. Edit `compatibility_db.json` with your game's PPSA ID
3. Submit a Pull Request

**Status values:**
- `Nothing` — does not boot
- `Menu` — reaches menus but not gameplay
- `Ingame` — reaches gameplay (may have graphical/audio issues)
- `Playable` — runs well enough to complete
- `Perfect` — no noticeable issues
- `Untested` — reported but not yet verified

### 3. Improve Documentation

- Fix typos, clarify instructions
- Add game-specific setup notes
- Translate README to other languages
- Write guides for specific hardware/configs

### 4. Engage on Issues

- Help reproduce bugs others report
- Share your system specs when a game works for you
- Suggest fixes or workarounds you've discovered

### 5. Code (When Source Is Available)

Once the source code is public, the biggest needs will be:
- **Linux support** — Windows-only currently, Linux port confirmed as planned
- **GPU vendor support** — mainly tested on NVIDIA, AMD/Intel need testing
- **Performance optimization**
- **UI/UX improvements**

## Guidelines

- **Search existing issues** before opening a new one
- **Attach the full log file** — not edited snippets
- **One game per issue** — makes tracking easier
- **Be patient** — single developer, early-stage project

## Code of Conduct

Be respectful. This is a labor of love — treat it that way.
