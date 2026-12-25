# PopMash Games 🍿 v1.4.6

**v1.4.6:** Link card (OG/Twitter share preview) redone banner-style: 3D popcorn mascot popping large, POPMASH GAMES, Pop in. Play free., popmash.pages.dev · 12 FREE GAMES (1200×630 og-card.png, cache-busted ?v=1.4.6).

**v1.4.5:** 🔥 Daily streak board: Join row now at the top of the sheet with a clear label; joined players always see their own highlighted (you) row with current streak/best even before live rankings catch up or outside the top 20; opening/joining republishes then refreshes. Streak sheet also shows 🏆 Game champions (top 3 of every game, 👑/🥈/🥉 beside name, 🔥 + streak days if they also have a daily streak) on the side on wide screens, below on mobile.

**v1.4.4:** 🏅 Just Sudoku leaderboard rows now show each player's best solve time as a time (e.g. 🏅 3:42) instead of raw seconds; entries without a time still show as before. LuminaChess rows rank and show by ♟️ Elo. Leaderboard medals: 👑 1st, 🥈 2nd, 🥉 3rd, 🏆 for the rest.
**v1.4.3:** 📧 Support & Suggest forms also send a backup copy to the PopMash backup folder.
**v1.4.2:** 🏆 Leaderboard fix — hub boards now check all 3 relays, accept the same entries the games publish (incl. 🏅 best score), wait longer for retained rankings, and fall back to a second CDN for the MQTT library.

**v1.4.1:** 🔥 Daily streak bar under the tagline — visit each day to grow it, last-7-days dots, best streak saved on the device, with a 🏆 community streak leaderboard (username only, opt-in).

**v1.4.0:** 🔗 Share button at the top of the hub (top-left, opposite the mascot; footer Share stays). Game links open in their own tab/window so the installed PopMash app stays on the main screen — reopening it from the home screen lands on the hub top instead of resuming the last game; explicit manifest scope.

**v1.3.9:** 🚀 Kernal Blaster card added to Arcade Games (12th game) with 🏆 Leaderboard button.


**v1.3.8:** Fine-print disclaimer stretched across the bottom of the hub — entertainment-only/as-is terms, no gambling or cash prizes, player conduct and child-supervision notes, third-party/trademark notice, and voluntary-donation wording.

**v1.3.7:** 🏆 Community Leaderboard button beside every game logo on the hub — opens that game's saved rankings (👑 #1, 🏆 everyone else, username only), cached on-device and refreshed live from the same community board the games publish to.

**v1.3.6:** All hub card logos bigger — 96px → 132px; Snake/Crazy 8s inset padding removed, Kernal Pop/Krossword thumbnails cropped tighter so the art fills the frame.

**v1.3.5:** PopMash Battleship card logo enlarged — thumbnail cropped to the wide banner art (no square padding) and shown in a wide frame up to 240px so it fills the card instead of shrinking.

**v1.3.4:** Kernal Konnect 4 card title wraps as KERNAL above KONNECT 4 (Konnect 4 kept together), same as Crazy 8s.

**v1.3.3:** Kernal Crazy 8s card title wraps as KERNAL above CRAZY 8S (Crazy 8s kept together on one line) so 8S no longer sits alone. (v1.3.2 added the Kernal Pop Arcade card.)
**v1.3.1:** 🃏🐍 Added Kernal Crazy 8s card (Card Games) and Kernal Snake card (new Arcade Games section), linking with ?src=popmash; thumbnails are inset SVG wrappers (kernal-crazy8s.svg / kernal-snake.svg) so the logos aren't cut off by the rounded corners. Meta descriptions updated.


**v1.3.0:** ❤️ Donate button at the bottom — popmashgames@gmail.com, with a thank-you message: it helps keep these games free and supports local families in the developer's area.
**v1.2.9:** 💬 Support & Feedback + 💡 Suggest a Game popups fixed — real buttons (not mail links), direct tap handling, centred form that always shows; Send auto-emails popmashgames@gmail.com with thank-you.
**v1.2.8:** 💬 Support & Feedback + 💡 Suggest a Game popups with fill-out fields; Send automatically emails popmashgames@gmail.com and shows a thank-you message (email/copy fallback if auto-send fails).

**Pop in. Play free.**

Hub site for PopMash Games — free browser games, no download:

- [Crib Clash](https://cribclash.pages.dev/?src=popmash-hub) — cribbage with friends
- [LuminaChess](https://luminachess.pages.dev/?src=popmash-hub) — learn chess the glowing way
- [Just Sudoku](https://justsudoku.pages.dev/?src=popmash-hub) — daily puzzle & Race a Friend
- [Kernal Crazy 8s](https://popmashcrazy8s.pages.dev/?src=popmash) — Classic + Countdown card game
- [Kernal Snake](https://kernalsnake.pages.dev/?src=popmash) — arcade snake, unlock Extreme

Single static `index.html`, deployed via Cloudflare Pages (popmash.pages.dev).
📧 Support/suggest email updated to popmashgames@gmail.com (v1.2.8).
