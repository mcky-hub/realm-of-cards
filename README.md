# 👑 Realm of Cards

▶️ **Play now:** https://mcky-hub.github.io/realm-of-cards/

🤝 Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

> Fire, water, earth and storm await your command. Lead your champions against the Dark Oracle!

A single-file HTML/CSS/JavaScript card battler (v1.49I). No installation, no dependencies — just open `index.html` in a modern browser (Chrome recommended) and play. All 18 classes, the Behemoth final boss and the secret Hero feature embedded AI-generated card portraits.

## 🎯 Goal

Both you and the Oracle start with **1000 HP**. Battle over **10 rounds**: reduce the Oracle to 0 HP, or finish round 10 with more HP left than the Oracle.

## 🃏 The Draft

20 face-down cards appear. Blind-pick any **10** — the Oracle automatically claims the remaining 10. You will not know what you picked until they are revealed, so every draft is a gamble!

## 📊 Reading a Card

| Stat | Meaning |
|---|---|
| **ATK** | Attack power — higher hits harder |
| **DEF** | Defence — blocks half its value from incoming damage |
| **SPD** | Speed — higher SPD strikes first |
| **HIT** | Accuracy — higher lands hits more often |
| **EVA** | Evasion — higher dodges more attacks |

Each stat rolls within ±10% of its class base value, so no two cards are exactly alike. Long-press (or focus) a card in your hand to peek at it up close.

## 🎁 Bonus Cards

After drafting, choose **1 of 5** bonus cards — or tap **Skip Bonus** for a pure challenge run. Three are face-down with boosted values. Bonuses apply to all your cards:

| Bonus | Face-up | Face-down |
|---|---|---|
| 💪 Power | ATK +12% | ATK +18% |
| 🛡️ Guard | DEF +22 | DEF +33 |
| ⚡ Swift | SPD +5, EVA +10 | SPD +8, EVA +15 |
| 🎯 Focus | HIT +50, CRIT +20% | HIT +75, CRIT +30% |
| 🌀 Evade | EVA +13 | EVA +19 |
| 💖 Life Stream | HP +125 | HP +175 |

## ⚔️ Battle

Each round, play 1 card from your hand. The Oracle answers with 1 of its own. Higher **SPD** strikes first; equal SPD strikes simultaneously. If the first strike is fatal, the fallen card cannot strike back. Played cards are consumed.

Every landed hit has a **10% critical chance** for **×1.5 damage**. Fast cards crit more: **+2% per 5 SPD**. Precise cards too: **+1% per 5 HIT over 100** (max +6%). A 🛡️ shield beside a damage number means the defender's DEF absorbed much of the blow.

## 🔮 Oracle Intent

Each round the Oracle **commits** its card in secret. Tap the Intent chip to spend a charge and reveal its **element** and one **trait** — 📜 High ATK, High DEF, High SPD, High EVA, High HIT or Balanced. No element reads **◇ No element**. Charges: Easy 5, Normal 3, Hard 2, Extreme 0 — in Extreme the intent is sealed. Plan your counter wisely!

## 🔥 Elements

Most cards carry an element. A favourable matchup **always crits** if it lands; an unfavourable one caps hit chance at 50%.

| Element | Beats |
|---|---|
| 🔥 Fire | 💨 Wind |
| 💧 Water | 🔥 Fire |
| 🪨 Earth | 💧 Water |
| 💨 Wind | 🪨 Earth |
| 🌑 Dark | ✨ Holy (and vice versa) |

## 👥 The 18 Classes

Base stats (ATK/DEF/SPD/HIT/EVA), before the ±10% roll:

| Class | ATK | DEF | SPD | HIT | EVA |
|---|---:|---:|---:|---:|---:|
| 🛡️ Knight | 100 | 30 | 5 | 85 | 7 |
| 🧙 Dark Mage | 95 | 20 | 8 | 100 | 11 |
| 🐉 Dragon | 120 | 25 | 4 | 100 | 0 |
| 🏹 Archer | 82 | 15 | 11 | 120 | 18 |
| ⚜️ Paladin | 95 | 40 | 7 | 90 | 0 |
| 👺 Goblin | 92 | 25 | 9 | 100 | 5 |
| 🧹 Witch | 80 | 15 | 8 | 110 | 24 |
| 🗿 Golem | 135 | 25 | 2 | 75 | 0 |
| 🐦‍🔥 Phoenix | 95 | 5 | 8 | 110 | 15 |
| 🗡️ Assassin | 95 | 0 | 15 | 65 | 30 |
| 🦄 Unicorn | 110 | 20 | 10 | 80 | 0 |
| 🦑 Kraken | 130 | 0 | 10 | 55 | 25 |
| 🧟 Zombie | 88 | 40 | 1 | 110 | 0 |
| 🧛🏼‍♀️ Demoness | 111 | 20 | 15 | 60 | 0 |
| 🥷 Ninja | 88 | 0 | 22 | 100 | 30 |
| ⚔️ Shieldmaiden | 90 | 48 | 8 | 90 | 8 |
| 🐍 Hydra | 100 | 12 | 7 | 90 | 16 |
| 🪓 Amazon | 120 | 0 | 10 | 80 | 0 |

## 👹 Final Boss: Behemoth

In **Round 10**, if your HP is above 100, the **Behemoth** replaces the Oracle's last card. He stands face-up in the arena, daring you to strike. His strength and element are for you to discover… if you survive. Win that match and Statistics counts a **👹 Boss defeated**.

## 🌱⚔️🔥 Battle Difficulty

- **Easy:** your damage is multiplied ×1.5.
- **Normal:** standard damage, Oracle plays randomly.
- **Hard:** the Oracle grows cunning — it commits cards that counter your hand, and you get fewer Intent charges.
- **Extreme:** intent sealed, Oracle damage ×1.25. Impossible mode. Good luck!

## 🎨 Themes & Frames

The realm's theme is randomised each launch; tap the theme button to cycle it. Card frames are dealt by fate each battle — yours and the Oracle's always differ. Both are purely cosmetic.

## 🪙 Gold, Shop & Helpers

**Earning Gold:** win a match on **Normal, Hard or Extreme** and you earn Gold equal to your remaining HP (finish with 230 HP, earn 230 Gold). Easy wins earn no Gold. **🌟 Perfect Victory:** win without losing any HP (healing does not count) to double your Gold on Normal/Hard/Extreme; on Easy you earn the Perfect Victory title only. Gold is saved on this device. New players start with 100 Gold.

**How to Shop:** tap **💲 Shop** on the title screen, then **Buy** beside a helper. Owned helpers are saved on this device and carry between matches.

| Helper | Price | Effect |
|---|---|---|
| ❤️ Heal | 1000 Gold | Restore 75 HP during battle |
| 💥 Crit | 1000 Gold | Your next landed hit is a critical hit (a miss keeps it armed) |
| 💨 Avoid | 1000 Gold | The Oracle's next landed hit misses instead (a natural Oracle miss keeps it armed) |
| 🛡️ Shield | 500 Gold | Halve the Oracle's next landed hit damage (rounding up) |
| ◇ Neutral | 500 Gold | Your next elemental card counts as no element for that round |
| 🔮 Refill | 500 Gold | +1 Oracle Intent charge (disabled on Extreme, where Intent is sealed) |
| 🎲 Reroll | 750 Gold | Re-deal the 5 bonus cards once, before choosing |
| 🍀 Lucky | 750 Gold | Reroll your next miss once; consumed only when a miss happens |

**Using helpers:** in battle rounds **3, 6 and 9** a helper bar appears — use **one helper per window** (on Extreme, only **once per match**). Reroll is used on the bonus screen instead, once per bonus screen and only before you choose a bonus card.

## 🧙 Your Name

On first launch the game asks for your champion name (max 8 characters, no skip). It is saved on this device and shown under 🧙 in battle, replacing "You". Rename anytime in 🏆 Statistics with ✏️ Rename.

## 🏆 Statistics

Finished games are recorded on this device: wins, losses, win rate, best victory and recent battles. Tap 🏆 Statistics on the title screen.

## 💡 Tips

- On Hard, avoid leading with an element the Oracle can counter.
- Save a fast, hard-hitting card for a finishing blow.
- Evade and Guard shine against the Oracle's guaranteed element crits.
- A face-down bonus is a gamble — its boost is bigger, but you choose blind.

## 🤫 Secrets

👑 Legend says a **Hero** sleeps somewhere on the title screen. Those who persistently poke at small things may wake him — but beware: he joins the blind draft, and the Oracle might claim him first…

✍️ The maker's **signature** can be coaxed out by those who honour his name repeatedly.

💀 **Hard** mode hides something worse for the truly stubborn. Impossible mode, some call it. Good luck!

---

*Made by Mcky ✦*

## Licence

MIT — see [LICENSE](LICENSE). Made by Mcky.
