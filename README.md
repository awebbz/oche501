# Oche 501

A 501 darts scorer for one to four players, built as an installable web app.

- Score by keypad, dart by dart, or by voice ("Alex, two 20s and a 5", "Greg bust", "undo").
- A caller voice reads out every score, with big-screen moments for 140s, 180s and game shot.
- Double out, legs, undo, checkout suggestions, match stats and lifetime history.
- Works offline and saves games on the device. Nothing is sent to a server.

## Run it

It's a static site with no build step. Serve the folder with any static host.
On Vercel: import this repository, keep the framework preset at "Other", and leave the build command empty.

## Voice support

- Android Chrome: voice works in the browser and in the installed app.
- iPhone: voice works in Safari with Siri turned on. In an app added to the home screen, Safari's speech recognition isn't available, so use the keyboard's mic in the text box instead. The caller voice works everywhere.
