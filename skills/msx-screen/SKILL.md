---
name: msx-screen
description: Fixed background part, play screen, redraw range and redraw bytes per frame on MSX. Use when redraw is too large.
---

# MSX Screen

- Fixed part: score, lives, gauge. No scroll. Redraw only when changed.
- Play screen: terrain and beam. Keep redraw range small.
- Count redraw bytes per frame. Report against the target.
- V9958 adds hardware horizontal scroll, commands in all modes, and YJK. Sprites stay as V9938.
