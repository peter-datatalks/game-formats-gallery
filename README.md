# Game Formats Gallery

Playable branded browser games, sorted into prize games (Tower Master, Match Mania), arcade games with scores and leaderboards (Penalty Pro, Hoop Rush, Slapshot, Front Wall, Conversion, Reaction Rush, Beat Master, Overtake Rush, Jumping Champion, Santa's Gift Rush, Golf Master, Gotland Ferry Adventure, Darts 501) and live venue games (Crowd Power). Each game has its own landing page with a description and the playable game.

Live: https://peter-datatalks.github.io/game-formats-gallery/

All clubs, sponsors, operators and athletes shown are fictional. The ferry operator in Gotland Ferry Adventure, Sjöstjärnelinjen, is made up. Rewards are demonstrations only.

Darts 501 is made for the Hungarian Darts Association (Magyar Darts Szövetség). Its sponsor names are invented placeholders, and the email addresses players enter stay on their own device: nothing is collected until the association's own endpoint is configured.

## Play offline

The gallery is an installable web app. The first visit saves every game on the device (about 6 MB). After that the whole library plays without a connection:

- **iPhone or iPad:** open the gallery in Safari, tap Share, then Add to Home Screen.
- **Android:** open it in Chrome and tap Install app (or the menu, then Install app).
- **Computer:** in Chrome or Edge, click the Install button in the address bar or on the gallery page.

Scores, personal bests and level progress are kept on the device. Crowd Power's phone joining needs a connection; its simulated crowd works offline. An installed app on iPhone keeps its own scores, separate from Safari.

`sw.js` and `app/manifest.webmanifest` are generated: after rebuilding any game into the gallery, run `node tools/make-offline.mjs` in the source workspace so the file list and version are updated. Any change to a file makes a new version, which devices pick up on their next visit while online.
