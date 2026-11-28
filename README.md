# Pip Pip Pow!

Endless domino logic puzzles for your phone or desktop. **Play: https://pippippow.win/**

Drop every domino on the board so each colored zone's rule comes true. Inspired by domino-and-region logic puzzles; every level here is generated in your browser.

## Features

- **Unlimited levels** in four difficulties (Easy, Medium, Hard, Expert). Level numbers are deterministic, so "Hard 37" is the same puzzle for everyone.
- **Daily puzzle** with a streak counter; browse back through earlier days.
- **Every puzzle has exactly one solution** — a built-in solver checks each one.
- Zone rules: exact sum, less than, greater than, all equal, all different, plus **ODD / EVEN** zones.
- Hints, undo, timer, star ratings, best times, share links, sounds, haptics, light and dark themes.
- Progress is saved on your device. No accounts, no tracking, no build step.

## Controls

- **Mouse / Touch:** Drag a domino over two empty squares and it turns to fit, across or down. Tap it to flip it end-for-end. Drag it off the board to return it to the tray.
- **Gamepad / Controller:**
  - **D-Pad / Left Stick:** Move the cursor across the tray, board cells, or active modal buttons.
  - **A:** Pick up a domino from the tray, place a held domino on the board, pick up a placed domino to move/remove it, or activate a modal button.
  - **X / RB / LB:** Rotate a held domino 90° (CW / CCW), or cycle through tray dominoes when not holding one.
  - **B:** Cancel / return held (or highlighted) domino to the tray, or close an open modal.
  - **Y:** Undo.
  - **Select / Back:** Hint.
  - **Start:** Open/close the help menu, or advance to the next puzzle when solved.

## Development

It's a single static file. Open `index.html`, or serve the folder:

```sh
python3 -m http.server
```

MIT licensed.
