# tsr-values
[README (1).md](https://github.com/user-attachments/files/36877959/README.1.md)
# tsr-values
# Tap Simulator: Reborn — Value Index (`index-v23.html`)

A single-file web app for tracking pet values, checking trades, pricing leaderboard pets, spotting undervalued pets, tracking live update timers, recording your **W / F / L** trades, hatching pets, and playing token-based casino games with a synced leaderboard.

## Quick Start

1. Open **`index-v23.html`** (or `index.html`) in any modern web browser.
2. No build step or local server is required for the **Index**, **W / F / L**, **Leaderboard**, **Undervalued**, **Audit**, **Update & Time**, or **Settings** tabs.
3. Optional: Click **Log in** in the top-right to create or sign into an account (powered by Supabase) so you can use the **Casino**, appear on the **Gambling Board**, and save entries in your **Records** tab.

## Tabs Overview

### 1. Index

Browse and filter all tracked pets by:

- Search (name, source egg, or tier)
- Tier, Status, Demand, Badge, and Evolved Power
- **Max exists** and **Under 5 exist** (`thin` badge for low-supply pets)

### 2. W / F / L (Trade Calculator)

Compare what **You give** vs. what **You get**.

- **Multipliers** (variants, mutations, evolved forms) apply multiplicatively, then each line rounds up (`Math.ceil`).
- **Leaderboard week bonus** (`Time Keeper` and `Riftshard`):
  - Week 1: `+50%`
  - Week 2: `+30%`
  - Week 3: `+25%`
  - Later weeks scale linearly down to `0%` on the current week.
  - Serial/Rank `#1` adds `+350` tokens.
- **Verdict logic** (based on `ratio = give / get`):
  - **`r < 0.8`** → **Win for you** (you receive more than you give)
  - **`r > 1.25`** → **Loss for you** (you give more than you receive)
  - **In between** → **Fair** (within 25%)
- **Add to records:** Right underneath the trade verdict, click **Add to records** (when logged in) to save the exact pets you gave, the pets you got, and the Win/Fair/Loss result directly into your **Records** tab.

### 3. Leaderboard

Price an individual leaderboard copy using a required **Serial #** and optional **Week #**, variant, and mutation.

### 4. Undervalued

Ranks priced pets with known copy counts by `price percentile - scarcity percentile`. Negative values highlight pets that are relatively cheap for how few exist.

### 5. Audit

Simulate an hourly aggregation pass using an IQR fence, median-weighted survivors, ceiling rounding, and a 4× cap per run. Logs value changes and lists open source conflicts.

### 6. Update & Time

Live clock with searchable browser time zones, plus Pacific-anchored countdowns for:

- **Bait shop restock** (60-minute cycle)
- **Weekly leaderboard close**

### 7. Records *(Account Required)*

Your **Records** tab tracks your account's progress and activity:

- **Casino Gambling Board Stats:** Shows your tokens gained and total lost across Daily, Weekly, Monthly, Yearly, and Lifetime (with a 1-hour manual refresh cooldown).
- **Top 3 Best Pets Hatched & Pet Index Progress:** Tracks your rarest hatched pets and Base, Golden, Diamond, and Rainbow index counts.
- **Saved W / F / L Trades:** Lists every trade you saved using the **Add to records** button directly inside the **W / F / L** tab, including what you gave, what you got, and the verdict. You can delete individual trade entries anytime.

### 8. Casino *(Account Required)*

You **must create an account and log in** to play in the Casino and view the gambling board. Token-based games synced with Supabase:

- **Egg Slots** (3-of-a-kind pays symbol multiplier, 2-of-a-kind returns stake; includes **⚙ Settings / Rules**)
- **Roulette** (single zero: even money `2×`, dozens `3×`, straight number `36×`; includes **⚙ Settings / Rules**)
- **Blackjack** (dealer stands on 17, blackjack pays `3:2`; includes **⚙ Settings / Rules**)
- **Poker** (5-card draw vs. 2 bots; includes **⚙ Settings / Rules**)
- **Pet Hatch** (50 tokens per egg; open 1, 7, or 11 at a time or toggle Auto Hatch with Golden, Diamond, Rainbow, and mutation rolls)
- **Texas Hold'em (vs AI)**:
  - Pick 2 to 8 AIs and choose your **Big Blind** stake.
  - You act as the **Big Blind** and always act **last** after the AIs, while an AI posts the **Small Blind** (half of your bet) and another AI holds the **Dealer** button.
  - Shows the exact call amount right above **Check / Call**, supports a custom raise amount greater than the current call amount, displays a live description of your hand beside your hole cards (such as *"You have a pair of tens"*), and includes a **⚙ Settings / Rules** button beside **Fold**.
- **Board** (Daily, Weekly, Monthly, Yearly, and Lifetime gained rankings plus separate Lost rankings)
- Claim `1,000` tokens every hour, or use **Bailout** for `+50` when under `10` tokens.

### 9. Settings

All preferences are saved locally in your browser (`localStorage`):

- **Mode:** Light / Dark
- **Background:** Sky and grass, Sunset, Night, Candy, **Aurora**, **Galaxy**, **Lava**, and **mutation backgrounds** (`Shiny`, `Ghost`, `Haunted`, `Bloodmoon`, `Frost`, `Cursed`, `Aurora`, `Galaxy`, `Electric`, `Void`)
- **Floating effects:** Snow (default), Twinkle stars, Bubbles, Falling coins, or None
- **Extras:** Tap sparkles, tap fade-ins, hover bounces, Secret X glow, and Godly/Ungodly shine
- **Win Confetti:** Toggle confetti burst when winning casino games
- **Animations:** Turning **Animations off** stops all animations, sparkles, confetti, and floating particles
- **Casino settings:** Default bet, spin speed, casino vibe (`Classic Arcade`, `Neon Midnight`, `Felt Table`), big bet alert, tip visibility, and hatch speed
- **Tier colors:** Customize text and outline/fill colors per tier
- **Titles:** Equip unlocked progressive and special titles to style your account button

## Security & Recent Fixes

- **Plain-text Gambling Board names (XSS fix):** `boardPaint()` creates DOM elements (`document.createElement`) and assigns usernames via `.textContent` instead of injecting raw HTML strings, preventing malicious usernames from executing code in other browsers.
- **W / F / L direction fix:** Corrected the ratio check so giving *less* than you get is properly reported as a **Win for you**, and giving *more* than you get is reported as a **Loss for you**.

## Data Storage

- **Local (`localStorage`):**
  - `tsr_v1` — Aggregated pet values and change log
  - `tsr_ui` — Theme, background, effects, titles, and casino settings
  - `tsr_bal_<userId>` — Local balance/cooldown backup
  - `tsr_rec_<userId>` — Saved W / F / L trades per logged-in user
  - `tsr_hatch_<userId>` — Hatched pets, top 3 rarest pulls, and index progress
- **Cloud (Supabase):**
  - User authentication and `profiles` table (username, balance, cooldowns, and gained/lost totals for the Gambling Board and Records tab).
