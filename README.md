# PACHMAN Classroom Screen

Original single-file classroom display app with a full-screen background, bottom widget dock, top-left menu, draggable widgets, backgrounds picker, and per-widget settings. No third-party code, assets, logos, or branding copied.

## Widgets
Work symbols, backgrounds, calendar, clock (analog + digital), dice/coin, draw, embed, event countdown, group maker, hyperlink, image, PDF, exit poll, QR code, randomizer (no-repeat name picker), scoreboard, stickers, stopwatch, sound level meter, text, timetable, timer (with loop), traffic light, video (YouTube/file), visual timer, webcam, to-do, soundboard, magic 8 ball.

## Saving
- **Autosave:** entire screen (layout, widgets, background, content, settings) saves to `localStorage` on every change and restores on load / after power loss.
- **Named screens:** save/open/delete multiple screens from the ☰ menu.
- **Export/Import:** JSON backup of all saved screens + current screen.

## Use
Open `index.html`, or publish with GitHub Pages. QR generation uses the `qrcode` CDN library. Mic/camera widgets ask permission and process locally.
