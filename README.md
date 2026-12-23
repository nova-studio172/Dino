# Dino

Chromium's `chrome://dino` T-Rex runner as a tiny standalone iOS app,
with a decorative Chrome-style toolbar (non-interactive, just for looks).

Game code, sprite sheet, sounds and styles are taken unmodified from the
Chromium project (`components/neterror/resources/`, version 120.0.6099.1),
Copyright 2014 The Chromium Authors, BSD-style license. Only the module
imports were stubbed so it runs standalone in a WKWebView. Thank you to
the Chromium authors.

Build: XcodeGen + Codemagic produce an unsigned IPA for sideloading.
