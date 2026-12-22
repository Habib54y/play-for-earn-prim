# PrimPlay 🎮

**Play for earn $PRIM** — premium community arcade hub.

**Live:** https://habib54y.github.io/play-for-earn-prim/

A premium, white, mobile-first community arcade hub with a PrimPlay PP 3D logo, hero banner, featured games row and distinct gameplay-matched cover art for every game for Primus Labs fans — built by **Developer [@Novelp99](https://x.com/Novelp99)** ([GitHub @Habib54y](https://github.com/Habib54y)). Unofficial fan-made project, not affiliated with Primus Labs.

![PrimPlay — Play for earn $PRIM](og-thumbnail.jpg)

## ✨ Features

- **104 original playable games** — all coded from scratch in vanilla JavaScript / Canvas / DOM, no copied games, no embeds
- **Level system in every game** — 🏅 level badge in the HUD, level-up every 100 score, canvas games speed up as you level
- **✨ AI Game Studio** — describe a game ("space coin game, fast, purple") and a playable custom game is generated instantly from smart templates (theme, colors, speed, collectibles). Save creations to **My Games** (localStorage)
- **Web3 login** — Connect Wallet via `window.ethereum` (`eth_requestAccounts`), shortened address, disconnect, paste-address view-only fallback for phone browsers without a wallet. Never asks for seed phrase / private key / signature
- **Points system (⋮ menu)** — play free without login; points only when wallet connected. Total points, level + progress bar, games played, daily streak, daily check-in (+20), best scores, local-device leaderboard. Points stored per wallet address in localStorage, daily cap per game (anti-spam)
- **Search + category filters**, game modal with score / level / restart / close, touch + mouse + keyboard controls
- **Premium white UI**, Primus orange `#FD4C00` accent, PrimPlay PP monogram 3D logo (header/banner/footer/favicon), hero banner with floating game tiles, featured row, sticky search/categories, distinct SVG cover scene per game, no music, no mascot
- OG/Twitter share cards, favicon, canonical, robots + sitemap

> ⚠️ Points are community game points stored on your device. They are **not** official $PRIM tokens and no token or reward is guaranteed.

## 🕹️ Featured Games (104 total)

| # | Game | Type |
|---|------|------|
| 1 | 🐍 Snake | Arcade |
| 2 | 🐤 Sky Flap (bird fly) | Arcade |
| 3 | 🧱 Brick Breaker | Arcade |
| 4 | 🧠 Memory Match | Brain |
| 5 | ⚡ Reaction Test | Skill |
| 6 | 🎯 Aim Trainer | Skill |
| 7 | 🔢 2048 Lite | Puzzle |
| 8 | 💣 Minesweeper | Puzzle |
| 9 | ❌ Tic Tac Toe vs AI | Brain |
| 10 | ✂️ Rock Paper Scissors | Skill |
| 11 | 🏗️ Stack Tower | Skill |
| 12 | 🟧 Block Dodge | Arcade |
| 13 | 🪙 Coin Catch | Arcade |
| 14 | ❓ Primus Quiz | Brain |
| 15 | 🔨 Whack-a-Mole | Skill |
| 16 | 🍉 Fruit Tap | Arcade |
| 17 | 🏎️ Lane Racer (car race) | Arcade |
| 18 | 🎲 Ludo vs Computer | Board |
| 19 | 🛡️ Primus Logo Run | Arcade |
| 20 | 📢 Siren Head Skip | Arcade |

Plus **84 themed variants** (Space, Ocean, Jungle, Desert, Neon, Candy, Winter, Volcano, Pirate, Farm, Galaxy, Rainbow × Catch/Dodge/Flap/Runner/Racer/Stack/Whack), each with its own distinct cover art matching its gameplay, and unlimited **AI Game Studio** creations saved in My Games.

## 📸 Screenshots

The share preview above (`og-thumbnail.jpg`, 1200×630) shows the site identity. Open the live site on mobile or desktop to see the PrimPlay hero banner, featured row, AI Game Studio panel, 104-game grid with distinct covers, in-game HUD with level badge, and the ⋮ points panel.

## 🛠️ Tech

Single `index.html` (HTML + CSS + vanilla JS, zero dependencies, zero build step), `og-thumbnail.jpg`, `robots.txt`, `sitemap.xml`. Hosted free on GitHub Pages. Works offline after first load except wallet connection.

## 🔗 Links

- Developer: [GitHub @Habib54y](https://github.com/Habib54y) · [X @Novelp99](https://x.com/Novelp99)
- Primus Labs: [Website](https://primuslabs.xyz) · [X](https://x.com/primus_labs) · [Discord](https://discord.gg/pdrNxRrApX) · [Telegram](https://t.me/primus_labs)

## 📄 License

MIT — see [LICENSE](LICENSE).


## PrimPlay Pro

- Player profile: avatar picker, name, global level + XP bar
- Daily quests with claimable community points
- Weekly tournament (local device, honest ranking)
- Achievements/badges, favorites, recently played
- Improved local leaderboard with your rank
- PWA: installable, offline cache via service worker
