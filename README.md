# Unicorn Magic

A cosy unicorn-making game for young children, built from Magic Cauldron. It has no ads and no purchases, and it works offline once installed.

- **Cauldron:** tap two ingredients, stir with your finger and cast the spell to make one of 55 unicorns.
- **Island map:** send unicorns exploring to find new ingredients and treasures.
- **Village:** unicorns play with the treasures they found. Unicorns with a stable room are in the village too.
- **Stable:** a bird's-eye barn. Walk around by tapping or with the arrows, give unicorns a room, and fill their food boxes. More rooms open as the collection grows.
- **Close-up:** tap a unicorn in the stable to pat it, brush its mane and tail, feed it, give it a bow and tap its horn for magic. 🔄 swaps it for another unicorn; 🚪 (tap twice) empties the room. Otherwise unicorns stay in their rooms.
- **Riding ring:** go out through the stable's right-hand door, or tap 🏇 (ride) or 🪢 (lead) in the close-up. Ride round the ring and over the jumps, or walk the unicorn on a lead. The gate at the top leads out to the big wide world.
- **Big wide world:** 20 areas in a line, each leading on to the next: 🌼 Flower Meadow (catch butterflies), 🏞️ Sparkly Creek (swim, catch jumping fish), 🏖️ Sunny Beach (splash in the waves), 🌈 Rainbow Bridge (walk across a musical rainbow), ☁️ Cloud Land (bouncy clouds), 🍄 Mushroom Forest (make mushrooms glow), 🍭 Candy Hills (collect sweets), 🪷 Fairy Pond (hop across lily pads to the fairy), ❄️ Snowy Valley (slide on ice, find presents) 💎 Crystal Cave (play the crystals' music), 🧚 Fairy Glade (follow the fairy light), 👑 Princess Garden (find the royal things), 💃 Royal Ballroom (light up the dance floor), 🌙 Starry Lake (catch shooting stars), 🌲 Spooky Woods (find monsters in the dark), 🎃 Pumpkin Patch (light the pumpkins), 🏚️ Haunted Garden (find keys, dodge ghosts), 🌋 Dino Volcano (cross the lava, hatch eggs), 🧜 Mermaid Lagoon (find pearls) and ✨ Starlight Palace (light a heart of stars: the finale).
  - Tap or drag anywhere, including on the unicorn, to move. Tapping a thing walks her over to it; it counts when she gets there.
  - Walk off the edge of the screen on a signpost's side to go to the next area.
  - Each area has one goal, shown at the top (tap it to hear it again). Finishing it finds a friend, who moves to the village, and opens the signpost to the next area.
  - Signposts show a picture of where they go; a 🔒 means "finish this area first".
  - 🗺️ jumps to any area that's open. The barn button goes straight back to the stable.

Progress is saved separately from Magic Cauldron's, so the two games never mix.

## Install on an Android tablet
1. Open the game's link in Chrome on the tablet, with Wi-Fi on.
2. Wait a few seconds for it to load, then tap Chrome's menu (⋮) → **Add to Home screen** → **Install**.
3. Open it from the new Unicorn Magic icon. It runs full-screen, and from then on it works without internet.

Uninstalling the app or clearing Chrome's site data erases progress.

## Updating
The game is hosted on GitHub Pages. Push a change to `main` and, a minute or two later, the tablet picks it up: the next time the game is opened with Wi-Fi it quietly downloads the new version, and shows it the time after that (or after closing and reopening it once more).

When you change `index.html`, it's still good to bump `CACHE` in `sw.js` (for example to `unicorn-magic-v3`) so old files are cleaned out.
