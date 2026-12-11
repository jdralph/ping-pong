# Ping Pong Tournament

A singles ping pong tournament app. Player profiles with flags, a live draw, point-by-point scoring with a serve indicator, best-of matches, quick matches, head-to-head records and career stats for every player.

Runs in any phone or computer browser. Players and stats can sync between your phone and computer through your GitHub account.

---

## How to put it online (GitHub Pages)

You only do this once. It takes about 5 minutes and costs nothing. These are the same steps you used for the beer pong app.

### 1. Make a new repository
1. On **github.com**, click the **+** at the top right, then **New repository**.
2. Repository name: `ping-pong` (no spaces).
3. Choose **Public**. GitHub Pages is free for public repositories only.
4. Tick **Add a README file**.
5. Click **Create repository**.

### 2. Upload the app
1. On the new repository page, click **Add file**, then **Upload files**.
2. Drag **all four files** onto the page: `index.html`, `icon.svg`, `apple-touch-icon.png` and `README.md`. The main file must be called exactly `index.html`.
3. Scroll down and click **Commit changes**. If it asks about replacing README.md, say yes.

### 3. Turn on GitHub Pages
1. Click **Settings** (top row of the repository).
2. Click **Pages** in the left menu.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Under **Branch**, choose **main** and **/ (root)**, then click **Save**.
5. Wait 1 to 2 minutes, then refresh. A green box appears with your link:

   `https://jdralph.github.io/ping-pong/`

### 4. Put it on your phone's home screen
- **iPhone (Safari):** open the link, tap **Share**, then **Add to Home Screen**.
- **Android (Chrome):** open the link, tap the **three dots**, then **Add to Home screen**.

---

## Sync stats between your phone and computer

GitHub Pages can only host the app, not save data. So the app saves your players, stats and the current tournament to a **private gist** (a small private file) on your GitHub account. Set it up once on each device:

1. On GitHub, go to **Settings › Developer settings › Personal access tokens › Fine-grained tokens › Generate new token**.
   (Direct link: https://github.com/settings/personal-access-tokens/new)
2. **Token name:** `Ping Pong`. **Expiration:** pick up to a year (set a reminder to make a new one).
3. Scroll to **Permissions**, open **Account permissions**, and set **Gists** to **Read and write**. Leave everything else as it is.
4. Click **Generate token** and copy it. GitHub only shows it once, so keep it in your notes or password manager.
5. In the app, open the **Players** tab, scroll to **Sync Across Devices**, paste the token and tap **Turn On Sync**.
6. Do step 5 on your other device with the **same token**. It loads everything from the first device.

How it works:
- The dot at the top right shows **Synced**, **Syncing…** or **Not synced**. Tap it to jump to the sync settings.
- Changes save to GitHub a couple of seconds after you make them. The app checks for changes from your other device when you open it, when you switch back to it, and every minute.
- Enter results on **one device at a time**. If both devices change things before syncing, the app asks which version to keep.
- The gist is private (only you can see it on your GitHub, under **Your gists**). The token stays in that browser and can only read and write gists.
- On iPhone, the Home Screen app and the Safari tab keep separate data, but with sync on they both load the same stats.

---

## Updating the app later
Repeat step 2 and upload the new `index.html` (the icons only need uploading once). Your players and stats are not affected.

---

## Quick guide
- **Players tab:** add everyone with a name and nationality. Tap a player for their career stats and head-to-head record against everyone they've played.
- **Stats:** matches, match W–L, win rate, games W–L, average point difference per game, best win streak, match points saved, deuce games won, comebacks (winning a game from 5 or more points down), points for and against, tournaments and titles. Match points saved and comebacks need games scored with **Live Scoring**.
- **Quick Match** (Players tab): pick two players and a length for a one-off match. It counts towards their stats but not tournaments or titles.
- **Head to Head** (Players tab): pick two players to see their record, games, points and recent results.
- **Setup tab, Live Draw:** tick who's playing (2 to 8), tap **Start Live Draw**, and choose Auto or Tap to Reveal. Players are drawn into positions No. 1, No. 2 and so on. **Live Draw Order** in step 3 keeps that order in the bracket.
- **Match Rules:** points per game (default 11, win by 2), match length (1 game, best of 3 or best of 5), and a separate **Finals Match Length** for the Grand Final and other finals.
- **Formats:** Double Knockout, Single Knockout (with an optional 3rd place playoff) and Round Robin, with the same finals options as the beer pong app (Grand Final, Top 3, Top 4, Page Playoff, Top 5).
- **Score tab:** tap a match.
  - **Live Scoring:** pick who serves first (or toss for it), then tap a player's side each time they win a point. The app shows who is serving, Game Point, Match Point and Deuce, and tells you when to swap ends. **Undo Point** fixes a mis-tap. Tap **Save Game** when the game ends.
  - **Enter Score:** pick the winner and type the points, for games you didn't score live.
  - In a best-of match the sheet reopens for the next game, and first serve swaps automatically.
  - Starting a match (or scoring its first point) marks it **In Game**, and other matches with those players show **Unavailable**.
- **Start Again** (Setup tab, after a tournament): **Save and Start Again** adds it to Past Tournaments and the stats.

---

## If something goes wrong
- **Page shows 404:** wait another minute or two, then refresh.
- **Sync says the token wasn't accepted:** the token may have expired. Make a new one (steps above) and paste it in on each device.
- **Changes not showing after an update:** refresh the page twice, or close and reopen the app.
