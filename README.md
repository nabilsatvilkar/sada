# SADA

Personal Android browser: bottom address bar, built-in ad/tracker blocking, HTTPS upgrade,
tracking-parameter stripping, no third-party cookies, per-site shields, desktop-site mode,
reader mode, find in page, tab switcher with swipe gestures. About 1 MB, no libraries.

## Gestures
- Swipe left/right on the bottom bar: next/previous tab
- Swipe up on the bar: tab switcher
- Double-tap the bar: scroll to top
- Long-press a link: new tab / copy / share
- Bar hides on scroll down, returns on scroll up

## Customise
- Add or remove blocked hosts: `app/src/main/assets/blocklist.txt`
- Default search engine: the duckduckgo.com line in `MainActivity.kt` (`navigate`)
