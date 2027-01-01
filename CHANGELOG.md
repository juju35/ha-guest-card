# Changelog

## 1.1.3 - 2027-01-01

### Fixes
- **`animations: false`** stops everything that moves in the card: its transitions too, and what still moved outside the illustrated header. Its states and its buttons stay.

### Performance
- The JavaScript files of the release are minified: they are about a quarter smaller, so dashboards download and read them faster. Nothing else changes.

## 1.1.2 - 2026-12-27

### Fixes
- With the classic header (`illustration: false`), a page scrolled to its end no longer moves up when the card is drawn again.
- On the mini card, the status pill is placed with the zoom button counted in: it no longer changes place after a drawing.
- When a value changes, the card is updated in place instead of being written again: hover, focus, scroll and animations are kept.

## 1.1.1 - 2026-12-26

### Fixes
- The dashboard no longer jumps back up when the card is drawn again.

## 1.1.0 - 2026-12-22

### Features
- The illustrated header is redrawn as a porch, day and night: a green door under its gable, a lantern, flower boxes, a string of lights and a tree.
- With guest mode on, the door opens on a lit hall and a suitcase has arrived; off, the door is closed and the lantern out. The mini card shows the same house.
- The picture fades in right of the text, whatever the length of the title and the width of the card.

## 1.0.3 - 2026-12-13

### Fixes
- Mini card: `illustration: false` now applies to the collapsed view too. Only the expanded view honoured it: the collapsed card kept the illustrated header. It now shows the full card's classic header — the badge, the title, the status pill and the Wi-Fi line that opens the QR code — and the zoom button works as before.

## 1.0.2 - 2026-12-12

### Fixes
- Translations: a card built while its language file was loading, before being attached to the page (masonry view, cached view, cold start of the iOS app), is redrawn once the file is in instead of staying in English. A file that fails to load is fetched again (after 1, 2, 4, 8 then 16 s), and the language picked in Home Assistant is fetched as soon as the card loads, along with the page's.
- Visual editor: option labels and choices are translated again once the language's file is in.
- Start / end guest mode button: the outline, radius and weight of the other ha-* cards' buttons (18 px radius, 13 px medium text), same size; Wi-Fi block, tiles and boxes with a 10 px radius.

## 1.0.1 - 2026-12-10

### Fixes
- Status pill: placed again whenever the card's width changes, even by a fraction of a pixel. The width was rounded, so a card crossing a CSS breakpoint by a quarter of a pixel kept the old placement, the title cut beside the pill.
- Status pill: a title or a label cut by less than a pixel is now seen — their whole widths are measured from their text (fractional), not from the whole-pixel scroll and client widths.

## 1.0.0 - 2026-11-27

### Features
- First release: `guest-card` and `guest-mini-card`, what a guest or a babysitter needs on one card. The guest Wi-Fi as a QR code (it opens full screen, centred), its password and the door code behind a button (masked again after 30 seconds and when the card leaves the page), the front door lock and the alarm as tiles, the evening's plan from a calendar and a list, and contacts to call (with the emergency number). A guest mode switch (`input_boolean`) with an optional end time drives the status and the *End guest mode* button. Illustrated header: a house whose door opens with guest mode, a porch light that breathes, stars by night. The mini card shows the state and the network on two lines, its QR code one tap away. Visual editor, light and dark themes, 22 languages.
