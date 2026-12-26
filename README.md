# tsr-values
# Tap Simulator: Reborn — Value Index (`index.html`)

A single-file web app for checking pet values, calculating **W / F / L** trades, recording your personal trade and lookup history, tracking update timers, and playing token casino games.

---

## Tabs & How They Work

1. **Index**
   - Search and filter pets by name, egg, tier, status, demand, badge, evolved power, and exist count.
   - While logged in, searches you type in the Index are logged automatically to your **Records** tab.

2. **W / F / L (Trade Calculator)**
   - Add pets to **You give** and **You get**, pick variants and mutations, and optionally enter Week # / Serial # for leaderboard pets.
   - **Fixed verdict logic:**
     - **Win for you** when you give **less** than you receive (`ratio < 0.8`).
     - **Loss for you** when you give **more** than you receive (`ratio > 1.25`).
     - **Fair** when the trade is within 25% either way.

3. **Leaderboard**
   - Price individual leaderboard pet copies with required serial number and optional week number.

4. **Undervalued**
   - Compares price percentile minus scarcity percentile to highlight pets that are priced low relative to how few exist.

5. **Audit**
   - Runs a local IQR-filtered aggregation simulation and displays the value change log and open conflicts.

6. **Update & Time**
   - Pick any browser time zone to view a live clock alongside the Pacific-anchored **Bait shop restock** (60-minute cycle) and **Weekly leaderboard closes** timers.

7. **Records** *(Account required)*
   - **Record a trade:** Log trades you've made with what you gave, what you got, the result (`Win`, `Fair`, or `Loss`), and an optional note. You can delete individual entries anytime.
   - **Lookup history:** Automatically tracks pets you search for in the Index while logged in, with a button to clear your lookup history.
   - All records are tied to your logged-in account and stored locally in your browser (`localStorage`).

8. **Casino** *(Account required)*
   - You **must create an account and log in** to play in the Casino and view the gambling board.
   - Includes **Egg Slots**, **Roulette**, **Blackjack**, **Poker** (5-card draw vs. two bots), and the **Board** (Daily, Weekly, Yearly, Lifetime).
   - **Hourly Claim & Bailout:** Claim `+1,000` tokens every hour, or use the `+50` bailout if your balance falls under 10.
   - **Security fix:** Player usernames on the gambling board are rendered strictly as plain text (via DOM `.textContent`) so HTML or script characters in a username can never execute in other people's browsers.

9. **Settings**
   - **Mode & Backgrounds:** Light/Dark mode plus Sky & Grass, Sunset, Night, Candy, **Aurora**, **Galaxy**, **Lava**, and **all mutation backgrounds** (Shiny, Ghost, Haunted, Bloodmoon, Frost, Cursed, Aurora, Galaxy, Electric, Void).
   - **Floating Effects:** Snow (default), Twinkle stars, Bubbles, Falling coins, or None.
   - **Extras & Win Confetti:** Toggle tap sparkles, tap fade-ins, hover bounces, Secret X glow, Godly/Ungodly shine, and win confetti.
   - **Animations off:** Disables all animations, sparkles, confetti, and floating effects at once.
   - **Casino settings:** Customize default bet, spin speed, table vibe (Arcade, Neon, Felt), big-bet alert, and game tips.
   - **Tier colors:** Customize text, outline/fill colors, and quick swatches for every tier.
