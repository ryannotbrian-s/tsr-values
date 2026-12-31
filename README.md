# tsr-values
# Tap Simulator: Reborn — Value Index (`index.html`)

A single-file web app for tracking pet values, checking trades, pricing leaderboard pets, spotting undervalued pets, tracking live update timers, recording your **W / F / L** trades, hatching pets, and playing token-based casino games with a synced leaderboard.

Created by **RyanNotBrians** (Roblox username `Dfw_Crypt0`) with the help of AI research and AI technology.

**Live site:** https://ryannotbrian-s.github.io/tsr-values/

The index currently tracks **159 pets** (133 priced): Secret I, II, III and X, Godly, Leaderboard, Release and Unknown tiers. Values are estimates in tokens, not guaranteed trade prices.

This is an unofficial fan site. Most pet pictures are screenshots from [demand.gg](https://www.demand.gg/tapsim-reborn/values/pets), and the game art belongs to its creators.

## How the Files Work

| File | What it is |
|---|---|
| `index.html` | The live site |
| `pets/` | Pet pictures, one file each, so they load side by side |
| `download/tsr-values.html` | The whole site in **one file**, pictures included. The live site never loads it; it is only for downloading |

## Downloading the Site

On the live site, open the **Index** tab and press **⬇ Download site**. You get one `index.html` with everything in it, which opens on your computer without the `pets` folder. Logging in and fonts need an internet connection.

## Updating the Live Site

- **Upload the one-file copy:** upload your edited file as `index.html` at the top of the repository. It works on its own.
- **Keep the faster version:** edit `index.html` in the repository, which uses the `pets/` folder. `download/tsr-values.html` doesn't update by itself, so change it too.

To upload: **Add file → Upload files → Commit changes**, wait a few minutes, then refresh with **Ctrl+Shift+R** (Windows) or **Cmd+Shift+R** (Mac).

## Quick Start

1. Open the **live site**, or open **`index.html`** in any modern web browser.
2. No build step or local server is required for the **Index**, **W / F / L**, **Leaderboard**, **Undervalued**, **Audit**, **Update & Time**, or **Settings** tabs.
3. Optional: Click **Log in** in the top-right to create or sign into an account (powered by Supabase) so you can use the **Casino**, appear on the **Gambling Board**, and save entries in your **Records** tab.

The header shows summary counts (tracked, priced, unpriced, disputed, under 5 exist), a creator button that opens a profile card with live pet counts and the three most valuable pets, and an **Updated daily** button.

**Publishing with GitHub Pages:** upload the newest HTML file to the repository as `index.html`. Keep the `pets` folder next to `index.html`.

## Tabs Overview

### 1. Index

Pets are listed from **highest base price to lowest**, with unpriced pets at the bottom.

- **Sort:** highest price, lowest price, A to Z, or rarest first
- **Favorites:** click a pet, then **Add to favorites**. Use **Favorites only** to see just those. Saved on your device.
- **👆 TOP button:** tap it to jump back to the top

- **Card view** (default): picture, tier, base value, Golden, Diamond and Rainbow prices, and exist count.
- **Table view:** value, exist count, odds, demand, trend and source count, plus badges (`Needs Data`, `Disputed Odds`, `Estimated`, `3+ sources`, `Not confirmed`) and an `Evolved` label.

Filter by search (name, source egg or tier), Tier, Status, Demand, Badge, Evolved Power, **Max exists** and **Under 5 exist**.

Unpriced pets show `N/A` (cards) or `UNPRICED` (table). **Disco Potato** shows `O/C` (owner's choice).

**Click a pet card** to:
- see its variant values
- add it to **You give** in the trade calculator
- log what you saw it sell for in the **Trade Plaza**. The log then shows an estimate halfway between the site value and the middle sale price. It is typed in by hand and saved only on your device.

#### Evolved pets

| Power | Pets |
|---|---|
| 1.25x | Sweet Peppermint Wyrm, Blood Holly Guardian, Snow-Capped Evergreen Colossus, Void Absolute Zero |
| 1.3x | Supernova Northern Star, Awakened Wreath Warden |
| 1.6x | Sour Peppermint Wyrm, White Holly Guardian Evo, Meltdown Absolute Zero, Overcharged Evergreen Colossus |
| 2.5x | Secret Peppermint Wyrm, Secret Holly Guardian |
| 3.25x / 9.5x / 22.5x | Operating System Evo / Evo 2 / OBLITERATED |

### 2. W / F / L (Trade Calculator)

Compare what **You give** vs. what **You get**. Both sides start empty: use **+ add pet** or **+ add tokens**. The pet list is in A to Z order.

- **Multipliers** apply multiplicatively, then each line rounds up.
- **Variants:** Normal `1×`, Golden `3.5×`, Diamond `6.5×`, Rainbow `11×`
- **Mutations:** Shiny / Ghost / Haunted `1.4×`, Frost / Cursed `1.9×`, Bloodmoon / Electric / Void `2×`, Aurora / Galaxy `2.9×`, Halloween `2.1×`, Gearworks `2.9×`
- **Event tags:** Halloween, Limited, Christmas. These are labels only and add no value.
- **Serial / Rank #** (1 to 1,000): `#1` is `1.55×`, `#2` is `1.2×`, `#3`, `67`, `69`, `100`, `420` and `911` are `1.1×`
- **Signed:** `1.55×`, with an optional signer name
- **Exists count you type in:** 1 is `1.55×`, 2 `1.45×`, 3 `1.35×`, 4 `1.25×`, 5 `1.15×`, 6 `1.05×`. It doesn't stack with the serial bonus; the higher one counts. Listed prices already allow for rarity.
- **Leaderboard week bonus** (`Time Keeper` and `Riftshard`): Week 1 `+50%`, Week 2 `+30%`, Week 3 `+25%`, then scaling down to `0%` on the current week (`CURRENT_WEEK` in the code, currently `10`).
- **Custom prices:** these use a set price instead of the multipliers:

  | Pet | Combination | Tokens |
  |---|---|---|
  | Nevermore | Diamond Cursed | 27,226 (42,200 at #1) |
  | Witches Hat (#1) | Golden Halloween | 35,700 |
  | Lucky Horseshoe | Diamond | 7,000 |
  | Snow-Capped Evergreen Colossus | Golden Cursed | 4,200 |
  | Arch Angel | Rainbow | 2,750 |
  | Capachula | Rainbow | 2,500 |
  | Tuskbreaker | Rainbow Electric | 2,500 |
  | Artificial Soul | Rainbow | 1,600 |
  | Wreath Warden | Diamond | 1,400 |
  | Sand Sovereign | Rainbow | 1,350 |
  | King Shroomie | Diamond Cursed | 1,100 |
  | Deadeye | Rainbow | 700 |
  | Tuskbreaker | Golden | 250 |

- **Godly pets** have their price set at Rainbow, with the base about 1/11 of it:

  | Rainbow value | Pets |
  |---|---|
  | 40 | Festive Cerberus |
  | 35 | Gingerbread Monarch, 30M Phantom Serpent |
  | 30 | Northstar Express, Stardust Shard |
  | 25 | Yule Warden |
  | 20 | Snow Angel, Peppermint Kitsune, Long Horn, Monarch Butterfly |
  | 10 | Forge Flare, Sailor Buddy |

- **Evolved dropdown:** appears for pets with evolved forms. An evolved form with no price is estimated from the base price × power.
- **Verdict** (`ratio = give / get`): below `0.8` is a **Win**, above `1.25` is a **Loss**, in between is **Fair**. A trade containing an unpriced pet isn't judged.
- **Copy for Discord:** copies both sides, totals and the result as a message.
- **Clear trade:** empties both sides.
- **Add to records:** when logged in, saves the trade and result to your **Records** tab.

### 3. Leaderboard

Price a leaderboard copy using a required **Serial #** and optional **Week #**, variant, mutation and event tag. A table lists every leaderboard pet's base value, exist count and demand.

### 4. Undervalued

Ranks priced pets with known copy counts by `price percentile - scarcity percentile`. Negative values highlight pets that are relatively cheap for how few exist.

### 5. Audit

Simulate an hourly aggregation pass using an IQR fence, median-weighted survivors, ceiling rounding, and a 4× cap per run. Prices set or worked out by the site owner are not moved. Logs value changes and lists open source conflicts. The samples are randomly generated, so this does not fetch real market prices.

**Run aggregation** is enabled only when logged in as `RyanNotBrians`.

### 6. Update & Time

Live clock with searchable browser time zones, plus Pacific-anchored countdowns for:

- **Bait shop restock** (4-hour cycle: 2, 6 and 10 AM and PM; turns red in the last minute)
- **Weekly leaderboard close** (Fridays at 12:01 PM Pacific; turns red in the last hour)

The default zone is `America/Vancouver`, and **Use my time zone** switches to your device's zone.

### 7. Records *(Account Required)*

Your **Records** tab tracks your account's progress and activity:

- **Casino Gambling Board Stats:** Shows your tokens gained and total lost across Daily, Weekly, Monthly, Yearly, and Lifetime (with a 1-hour manual refresh cooldown).
- **Top 3 Best Pets Hatched & Pet Index Progress:** Tracks your rarest hatched pets and Base, Golden, Diamond, and Rainbow index counts.
- **Saved W / F / L Trades:** Lists every trade you saved using the **Add to records** button directly inside the **W / F / L** tab, including what you gave, what you got, and the verdict. You can delete individual trade entries anytime.

### 8. Casino *(Account Required)*

You **must create an account and log in** to play in the Casino and view the gambling board. Token-based games synced with Supabase:

Picking a game shows only that game. **⚙ Settings / Rules** opens a side panel explaining how to play, card values and hand rankings.

Tokens are fake and have no real-world value. Bets can be preset or custom, bets of `500` or more ask for confirmation (can be turned off), and **Show all** displays every game at once.

- **Egg Slots** (3-of-a-kind pays symbol multiplier, 2-of-a-kind returns stake; includes **⚙ Settings / Rules**)
  - Multipliers: 🥚 `2×`, 🐣 `4×`, 🦎 `10×`, 🐉 `30×`, ✨ `150×`, 👑 `1,000×`
- **Roulette** (single zero: even money `2×`, dozens `3×`, straight number `36×`; includes **⚙ Settings / Rules**)
- **Blackjack** (Hit, Stand or Double; dealer stands on 17, blackjack pays `3:2`; includes **⚙ Settings / Rules**)
- **Poker** (5-card draw vs. 2 bots; bet 10, 50, 100, 250, 500, 1,000 or a custom amount; a win pays 3× your bet and ties split the pot; includes **⚙ Settings / Rules**)
- **Pet Hatch** (50 tokens per egg; open 1, 7, or 11 at a time or toggle Auto Hatch with Golden, Diamond, Rainbow, and mutation rolls)
  - Variants: Golden `1 in 25`, Diamond `1 in 100`, Rainbow `1 in 500`
  - Mutations: from Shiny `1 in 50` up to Void `1 in 5,000`
  - Pets use their listed odds; pets without listed odds use a default for their tier
  - Finding a new pet pays `10` to `100,000` tokens depending on how rare the pull is
- **Texas Hold'em (vs AI)**:
  - Pick 2 to 8 AIs and choose your **Big Blind** stake.
  - You act as the **Big Blind** and always act **last** after the AIs, while an AI posts the **Small Blind** (half of your bet) and another AI holds the **Dealer** button.
  - Shows the exact call amount right above **Check / Call**, supports a custom raise amount greater than the current call amount, displays a live description of your hand beside your hole cards (such as *"You have a pair of tens"*), and includes a **⚙ Settings / Rules** button beside **Fold**.
  - The number of AIs sets the largest Big Blind:

    | AIs | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
    |---|---|---|---|---|---|---|---|
    | Max Big Blind | 100 | 200 | 350 | 600 | 1,000 | 1,500 | 2,500 |
- **Board** (Daily, Weekly, Monthly, Yearly, and Lifetime gained rankings plus separate Lost rankings; top 50, snapshot rebuilds every 8 hours)
- Hourly claims and redeem code tokens count toward your gained totals.
- **Redeem Code** (login required) unlocks extra rewards.
- Claim `1,000` tokens every hour, or use **Bailout** for `+50` when under `10` tokens.

### 9. Settings

All preferences are saved locally in your browser (`localStorage`):

- **Mode:** Light / Dark
- **Background:** Sky and grass, Sunset, Night, Candy, **Aurora**, **Galaxy**, **Lava**, and **mutation backgrounds** (`Shiny`, `Ghost`, `Halloween`, `Bloodmoon`, `Frost`, `Cursed`, `Aurora`, `Galaxy`, `Electric`, `Void`)
- **Floating effects:** Snow (default), Twinkle stars, Bubbles, Falling coins, Falling TSR tokens, or None
- **Extras:** Tap sparkles, tap fade-ins, hover bounces, Secret X glow, and Godly shine
- **Game animations:** dealing cards, bouncing reels, win banners, floating token amounts and popping pets
- **Win Confetti:** Toggle confetti burst when winning casino games or earning new-pet rewards
- **Animations:** Turning **Animations off** stops all animations, sparkles, confetti, and floating particles
- **Casino settings:** Default bet, spin speed, casino vibe (`Classic Arcade`, `Neon Midnight`, `Felt Table`), big bet alert, tip visibility, and hatch speed
- **Rows and text:** Roomy or compact rows, normal or big text
- **Tier colors:** Customize text and outline/fill colors per tier
- **Reset to default:** Restores the default settings
- **Save transfer:** Export a save code, download a `.json` file, or import one to move progress between a local file and the live site
- **Titles:** Equip unlocked progressive and special titles to style your account button

#### Titles

**Progressive titles** unlock by lifetime tokens gained:

| Title | Tokens | Title | Tokens |
|---|---|---|---|
| Noob | 50 | Godlike | 25,000 |
| Beginner | 100 | Magma | 50,000 |
| Novice | 250 | Dark Matter | 100,000 |
| Pro | 500 | Prismatic | 250,000 |
| Master | 1,000 | Void | 500,000 |
| Hacker | 5,000 | Nebula | 750,000 |
| Immortal | 10,000 | Supernova | 1,000,000 |

**Special titles:**

- **30 Mil:** find 25 new pets
- **Reborn:** find 50 new pets
- **Hatching God:** open 10,000 eggs
- **Shadow Hatcher:** hatch 25 Secret pets
- **Unlocked for everyone:** Advent 2026, Naughty List, OG, Treetopper, Mining Legend, Enchanted, Goldsmith, Nest Keeper, Tapin
- **Secret:** Real Trader (accessed with a redeem code)

## Accounts

- Usernames are 3–24 characters (letters, numbers, `.` `_` `-` `'`).
- Passwords need at least 6 characters with an uppercase letter, a lowercase letter and a number.
- While logged in, **Share Code** (in the account window) creates a code containing your save data. **Login with Share Code** loads it on another device. It is not a password sign-in, so cloud syncing may not work from it.
- Only use share codes and save files that you created yourself.

## Security & Recent Fixes

- **Plain-text Gambling Board names (XSS fix):** `boardPaint()` creates DOM elements (`document.createElement`) and assigns usernames via `.textContent` instead of injecting raw HTML strings, preventing malicious usernames from executing code in other browsers.
- **W / F / L direction fix:** Corrected the ratio check so giving *less* than you get is properly reported as a **Win for you**, and giving *more* than you get is reported as a **Loss for you**.

- **Casino fixes:** Poker no longer deals duplicate cards, A-2-3-4-5 counts as the lowest straight, poker ties split the pot, a winning Hold'em hand pays back at least what you put in, and two blackjacks tie.

### Known limitations

- Balances, hatches, board totals and the audit lock are handled in the browser, so treat the Gambling Board as for fun only.
- Records period figures (Daily, Weekly and so on) can show old numbers until refreshed.
- Changing the default bet doesn't update a game where you've already picked a bet.
- Timers use `America/Vancouver`. British Columbia now stays on daylight time all year, so in winter this is one hour ahead of US Pacific time.
- Trade Plaza sales can't be read from the game automatically.

## Data Storage

- **Local (`localStorage`):**
  - `tsr_v1` — Aggregated pet values and change log
  - `tsr_ui` — Theme, background, effects, titles, and casino settings
  - `tsr_bal_<userId>` — Local balance/cooldown backup
  - `tsr_rec_<userId>` — Saved W / F / L trades per logged-in user
  - `tsr_hatch_<userId>` — Hatched pets, top 3 rarest pulls, and index progress
  - `tsr_recsnap_<userId>` — Stats shown in Records since your last refresh
  - `tsr_recref_<userId>` — Time of the last Records refresh
  - `tsr_redeem_<userId>` — Redeemed rewards
  - `tsr_view` — Card or table view
  - `tsr_favs` — Favorite pets
  - `tsr_plaza` — Your Trade Plaza sales log
- **Cloud (Supabase):**
  - User authentication and `profiles` table (username, balance, cooldowns, and gained/lost totals for the Gambling Board and Records tab).
  - `profiles` columns used: `id`, `username`, `bal`, `last`, `bail`, `updated_at`, `profit_daily`, `profit_weekly`, `profit_yearly`, `profit_lifetime`, `daily_gained`, `weekly_gained`, `monthly_gained`, `yearly_gained`, `lifetime_gained`, `daily_lost`, `weekly_lost`, `monthly_lost`, `yearly_lost`, `total_lost`
