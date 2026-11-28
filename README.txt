BiteVoyage CHESS Grandmaster V1.0
=================================
Repository: yesafrica-byte/bitevoyage-chess (Public)
Deploy: GitHub Pages / main / root. Keep icons/ and pieces/ directories intact.
No npm, CDN or backend dependencies. Original rules, AI, SVG pieces and raster assets.
Main entry index.html. Install entry install.html. Blogger bridge uses an iframe and origin-checked height messages.
The standalone installed app opens index.html directly; it does not redirect to the Blogger page. This enables offline play after successful cache installation.
The Blogger iframe and installed/standalone app may use separate storage partitions. No account, server or remote multiplayer.
AI: local worker iterative deepening negamax; 5 difficulty presets; not Stockfish, not Elo-calibrated. One-ply fallback if the Worker fails. Evaluation is heuristic, not a win probability.
Rules: standard moves, castling, en passant, promotion, checkmate, stalemate, common insufficient material, fivefold/75 move auto draws, current-position threefold/50 move claim. No prospective-move claims; rare dead positions and timeout mating-material exceptions are simplified. Not an official tournament arbiter.
Puzzles: 7 original one-move mate positions rotating by Asia/Seoul date; multiple valid mates accepted.
Ads: only Blogger body, four supplied client/slot pairs, one loader, external bridge queues 4 pushes. Standalone app has no ads.
For updates, change sw.js CACHE version and update CSS/JS references if needed. Verify real deployment and install on devices before promotion.
