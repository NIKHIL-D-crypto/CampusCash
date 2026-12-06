CampusCash (v4.5.0) - Mulberry Noir x Saffron redesign, motion, line icons + plain copy
=====================================================================================

HOW TO USE
1. Extract the ZIP. You get one folder, CampusCash, with four pages:
   index.html  overview.html  wallet.html  404.html
2. Open index.html in Chrome (a file preview works too).
   Keep all four files in the same folder so the links between pages work:
   - index.html links to overview.html and wallet.html
   - overview.html and wallet.html link back to index.html

EVERY PAGE IS SELF-CONTAINED
Each .html file has all of its CSS and JavaScript inside it. No separate .css or .js files,
no CDNs, no fonts or network requests. Each page works offline, even if opened on its own.
The Content Security Policy blocks all network access (connect-src 'none').

4.2.1 PLAIN COPY
- Section headings are now plain labels that match the navigation: Add an entry, Analytics, Activity, Budget.
- The privacy message is said once (About, plus the four badges) instead of in about eight places.
- Removed filler lines ("Totally optional", "ignore it if it doesn't", "so the balance is always honest").
- Story pages use the app's own terms: Month overview, Money in, Money out, Left to spend, Card wallet.
- The 404 page is plain: "Page not found", a short explanation and the request details. The coin still flips.

4.2.0 LINE ICONS
- Every emoji and symbol icon (category and income-source icons, lock, card, receipt, sun/moon, sparkles, arrows,
  edit and delete) is now a line icon from one matching set, so the app looks the same on every phone.
- The sparkle (star) symbols are gone. Icons use the current text colour, so they follow the theme.
- Typographic characters stay as text: the rupee sign, the minus in amounts and the dots that hide numbers.

4.1.0 MOTION (small, purposeful animation; all of it is off in Lite Mode and with reduced motion)
- Numbers count up: Left to spend, Money in, Money out and Carried over roll to their new value with a soft glow
  (gold when it goes up, rose when it goes down).
- Entries land and leave: a new or edited entry slides into Recent entries and Activity with a short highlight;
  a deleted entry collapses away before the Undo message. The Save button ticks.
- Charts draw in when they scroll into view: the donut sweeps round and the day bars grow up. The budget bar fills,
  and pulses once when you cross 80% and 100%.
- Press feedback: buttons, dock tabs, segmented buttons, pills, toggles and the edit/delete buttons squeeze when
  pressed, and Android phones give a tiny vibration on key taps.
- The dock has a sliding highlight with a bouncing icon, and the + spins when tapped.

4.0.2: the manifest now has its own fixed id ("campuscash-pwa"), so Chrome tracks this app by a name that no
  earlier install attempt could have used.

4.0.1 FIX (install problem)
- The service worker now saves each file separately, so one missing file can no longer stop the app from installing.
- Removed the manifest "id" (it pointed at the root of your whole github.io account instead of this project).
- Upload the icons/ folder together with the pages: the manifest needs icon-192.png and icon-512.png to exist.

WHAT CHANGED IN 4.0.0 (since the published 3.4.1)
Appearance and interaction only.
- Complete colour redesign, "Mulberry Noir x Saffron", following a 60:30:10 split:
  60% background (mulberry-black in dark, oat-milk cream in light, with soft saffron and rose light),
  30% glass surfaces (plum glass in dark, warm-white glass in light), 10% accent (saffron in dark, paprika in light).
- Atmospheric background in BOTH light and dark themes (a fixed full-screen layer, so it also works on iOS).
- Text colours re-tuned for strong contrast in both themes.
- Glass sliding buttons (a spring-loaded glider) for Job / Family / Other, All / Income / Spending and Add to card / Take out.
- Wallet card, rupee coin, overview rings, story tints, dock "+" button and chart colours moved to the new palette.
- New app icons, manifest and browser theme colours.
- Also included since 3.4.1: install-as-app (PWA) and offline support, Lite Mode, refined glass surfaces, forms and dialogs.

NOT CHANGED
Calculations, element IDs, saved-data format and storage keys, the contact email, and every feature
(income/expenses, budget, carry-over, recap, analytics, backup/restore, CSV export, card wallet PIN and
encryption, overview story). Your saved data and existing backups keep working.

NOTE
Data is stored in the browser's localStorage. Pages opened from the same place (for example all from
the same folder in Chrome) share it. Use Export backup regularly.


INSTALL AS AN APP (PWA)
=======================
Extra files in this folder: manifest.webmanifest, sw.js and the icons/ folder. Keep them next to the four pages.

1. Upload the whole folder to HTTPS hosting (for example GitHub Pages) or open it from localhost.
   Installing and offline mode do NOT work from a file:// preview. They need http(s).
2. Open index.html in Android Chrome, then menu (three dots) > "Install app" (or "Add to Home screen").
3. After the first visit the app opens offline. Your data stays in this browser/app (localStorage).

SHIPPING AN UPDATE
After changing any page, open sw.js and change CACHE ("campuscash-shell-v1" -> "-v2"). Devices then fetch the new files.
Pages try the network first, so an online visit already shows the latest saved version.

WHAT THE PWA LAYER CHANGED IN THE PAGES
- Added <link rel="manifest">, theme-color, Apple/Android app meta tags and icon links in the head of index/overview/wallet.
- Added a small script before </body> that registers sw.js (only on http/https).
- Content Security Policy now also allows manifest-src 'self', worker-src 'self' and img-src 'self'.
  Network access is still blocked (connect-src 'none').
Nothing else in the pages was changed.


DISPLAY MODES: PREMIUM AND LITE
===============================
Every page has a "Lite Mode" button in the top bar, next to the light/dark switch.
- Premium (default): frosted glass, backdrop blur, atmospheric gradients, soft glow and shadows, smooth transitions.
- Lite (button on): no backdrop blur, static gradient background, flat shadows, no glow, no floating symbols or looping
  animations, dialogs fade in. Same layout, colours and type, so it still looks finished, and it runs smoother on older phones.
The button shows its state (filled green = Lite on) and works with the keyboard (Tab, then Enter or Space).
The choice is saved in localStorage under "cc-perf", is separate from light/dark, applies before the page paints,
and carries across index, overview, wallet and 404 (and across open tabs). Premium is the default until someone chooses Lite.


THEME SWITCH ANIMATION
======================
Switching light/dark plays a "liquid light" reveal (about 0.8 s). It starts at the centre of the sun/moon control and spreads
across the screen with an organic, slightly elliptical edge, then reveals the other theme behind it. Layers: a bright light rim,
a faint eclipse-like shadow ahead of it, a thin echo ring and a soft lime/green wash trailing behind, and a small core flare at
the toggle. The new theme also settles in from a very slight push-in for depth. Colours, tokens and the theme code are unchanged;
the page's own handler still does the switching and saving.
Smoothness: the motion is sampled from one easing curve (32 steps, 72-point edge) so every layer follows the same path; the
light layers move with transforms; and while it plays, looping decorative animations and colour fades are held so the page
underneath is not repainted.
- Uses the browser's View Transitions API. Browsers without it get a short colour cross-fade with an expanding light orb.
- Lite Mode uses a plainer, faster reveal with no glow layers.
- Reduced motion: the theme switches instantly, with no animation.
- Rapid clicks during the animation are ignored, and all temporary layers are removed when it ends.
