# PACHMAN Classroom Screen

Original single-file classroom display app inspired by common classroom-screen functionality. No ClassroomScreen code, assets, or branding copied.

## Use
Open `index.html` in a browser, or publish the folder with GitHub Pages.

## Features
- Draggable, resizable, removable, minimizable, renameable widgets
- Clock/date, timer, stopwatch, calendar
- Random name picker, dice, group maker
- Traffic light, optional microphone noise meter
- Editable text, drawing whiteboard, image embed, QR generator
- Poll, to-do list, soundboard tones
- Pac-Man blue/red theme plus ocean, sunset, forest, space, and light backgrounds
- Fullscreen mode
- Layout and widget contents auto-save to browser localStorage

## Notes
- QR generation uses the `qrcode` library from jsDelivr CDN, so QR creation needs internet the first time the library loads.
- Noise meter asks for microphone permission and processes audio locally.
- To customize: edit widget types in `TYPES`, templates in `bodyHTML()`, behavior in `initWidget()`, and themes in `THEMES` inside `index.html`.
