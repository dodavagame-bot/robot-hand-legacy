# Robot Hand Legacy

A servo simulator for a 5-finger robot hand. Move the fingers on screen,
then copy real Arduino / ESP32 code with the exact angles you picked.

## What it does

- An SVG robot hand drawn entirely with code. Each finger has 3 joints
  that curl as its servo angle goes from 0° (straight open) to 180°
  (fully curled into the palm).
- 5 finger sliders — thumb, index, middle, ring, pinky — each labeled
  with its servo pin.
- Grip presets: Open Hand, Fist, Point, and Rock.
- A grip-strength meter that averages all five finger angles.
- A live Arduino / ESP32 code block: `Servo` objects, `attach()` on pins
  3, 5, 6, 9, 10, and `write()` calls that update as you move the sliders,
  with a Copy Code button.

## How to use

Open `index.html` in any browser, or serve the folder with GitHub Pages.
No build step and no internet connection needed. To use the code on real
hardware, paste it into the Arduino IDE (for ESP32, swap `Servo.h` for the
ESP32Servo library, as noted in the code comments).

## Tech

- One single `index.html` file: HTML, CSS, and plain JavaScript.
- The hand is SVG shapes moved by JavaScript. No images, no external
  assets, no CDN, no libraries.
- Responsive layout for phone and desktop. Black/white design with one red accent.

## Honest disclosure

AI built this initial version at Nemour's request. No Hackatime time is
claimed for it. Nemour will edit it and learn from it in VS Code — changing
the code himself — before shipping it as his own project.
