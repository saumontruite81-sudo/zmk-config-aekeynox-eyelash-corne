# Eyelash Corne — Ergo-L / Selenium 2TK

This branch extends `ergol` with the official Ækeynox 2TK HRM mode, scoped to the Eyelash Corne. macOS must use the native Ergo-L input source; the firmware sends physical QWERTY alpha keycodes. Upstream HRM, timing, layer definitions, hardware and dependencies are unchanged.

Physical thumb row, left to right (outer to inner on the left; inner to outer on the right):

| Hyper | Backspace / Nav | Tab / Shift | Enter / Symbols | Space / Nav | Right Cmd |
|---|---|---|---|---|---|

The outer left key is native sticky Hyper (Ctrl+Option+Shift+Cmd; 2s timeout, consumed by the next non-modifier key). The outer right sends Right Command (RGUI) on every layer; configure Right Command as Spokenly's toggle shortcut on both the MacBook keyboard and Corne. The left-side Command modifier used by HRM and Hyper remains unchanged. Both bonus keys are available on every layer. The other four positions retain the upstream 34-key mapping (LT1/LT2/RT2/RT1) on **all** layers, as used by the upstream Cradio keymap. The extra 3TK-only reach bindings are intentionally dropped. This preserves the 2TK Symbols-to-Num/Caps Lock, AltGr, NumLock exit and FnMedia reset/Studio bindings.

Hold either main thumb for NavNum, both for FnMedia. The existing NumLock entry/exit remains intact. The official 2TK variant uses Caps Lock on the Symbols layer secondary left thumb; do not assume 3TK double-sticky-Shift Caps Word exists in 2TK.

## Build / flash

GitHub Actions builds both halves and an optional settings-reset image. Download the firmware-selenium artifact for branch `ergol-2tk`. Flash the matching left and right UF2 files using the existing board's bootloader procedure. Do not flash settings_reset unless troubleshooting pairing. To roll back, flash both corresponding UF2 files from the `ergol` branch.

Sources: https://github.com/OneDeadKey/zmk-config-aekeynox and https://zmk.dev/docs/keymaps/behaviors/sticky-key .

Physical comfort and actual key behavior must be validated on the keyboard after flashing.
