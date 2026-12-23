# Unicorn Magic

A cosy unicorn-making game for young children, built from Magic Cauldron. It has no ads and no purchases, and it works offline once installed.

- **Cauldron:** tap two ingredients, stir with your finger and cast the spell to make one of 55 unicorns.
- **Island map:** send unicorns exploring to find new ingredients and treasures.
- **Village:** unicorns play with the treasures they found. Unicorns with a stable room are in the village too.
- **Stable:** a bird's-eye barn. Walk around by tapping or with the arrows, give unicorns a room, and fill their food boxes. More rooms open as the collection grows.
- **Close-up:** tap a unicorn in the stable to pat it, brush its mane and tail, feed it, give it a bow and tap its horn for magic. 🔄 swaps it for another unicorn; 🚪 (tap twice) empties the room. Otherwise unicorns stay in their rooms.
- **Riding ring:** go out through the stable's right-hand door, or tap 🏇 (ride) or 🪢 (lead) in the close-up. Ride round the ring and over the jumps, or walk the unicorn on a lead. The gate at the top is closed for now; it will lead to the open world.

Progress is saved separately from Magic Cauldron's, so the two games never mix.

## Install on an Android tablet
1. Open the game's link in Chrome on the tablet, with Wi-Fi on.
2. Wait a few seconds for it to load, then tap Chrome's menu (⋮) → **Add to Home screen** → **Install**.
3. Open it from the new Unicorn Magic icon. It runs full-screen, and from then on it works without internet.

Uninstalling the app or clearing Chrome's site data erases progress.

## Updating
The game is hosted on GitHub Pages. Push a change to `main` and, a minute or two later, the tablet picks it up: the next time the game is opened with Wi-Fi it quietly downloads the new version, and shows it the time after that (or after closing and reopening it once more).

When you change `index.html`, it's still good to bump `CACHE` in `sw.js` (for example to `unicorn-magic-v3`) so old files are cleaned out.
