# Dino

The classic endless-runner dinosaur game as a tiny standalone iOS app.
Tap to jump, hold the lower half of the screen to duck. Works offline,
dark mode aware, high score saved on device.

The game mechanic is inspired by Chromium's `chrome://dino` easter egg;
this implementation is written from scratch (canvas + vanilla JS in a
WKWebView shell) and contains no Chromium code or assets. Thank you to
the Chromium authors for the original idea.

Build: XcodeGen + Codemagic produce an unsigned IPA for sideloading.
