<p align="center">
  <img src="store/feature-graphic.png" alt="Tonk: Knock. Spread. Talk your talk." width="100%">
</p>

<p align="center">
  <a href="https://github.com/naperry2011/tonk/actions/workflows/ci.yml"><img src="https://github.com/naperry2011/tonk/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/Flutter-3.44-02569B?logo=flutter&logoColor=white" alt="Flutter 3.44">
  <img src="https://img.shields.io/badge/Android%20%7C%20iOS-0B4A2F?logo=android&logoColor=white" alt="Android and iOS">
  <img src="https://img.shields.io/badge/web-vanilla%20JS-F2C14E?logo=javascript&logoColor=black" alt="Web: vanilla JS">
  <img src="https://img.shields.io/badge/license-MIT-8E1B2E" alt="MIT license">
</p>

<h3 align="center">Pull up a chair. The cookout card game, in your pocket.</h3>

<p align="center"><i>Low lamp, green felt, a slow beat in the back.</i></p>

<p align="center">
  Lay your spreads, hit theirs, and knock when you think you're holding the lowest hand.<br>
  Guess wrong and the table <i>will</i> let you hear about it.
</p>

---

## The Table

<p align="center">
  <img src="store/screenshots/1-home.png" alt="Home: level, bankroll, and the daily challenge" width="23%">
  &nbsp;
  <img src="store/screenshots/2-table.png" alt="The table mid-round" width="23%">
  &nbsp;
  <img src="store/screenshots/3-round-end.png" alt="Round over: hands, pot, and XP" width="23%">
  &nbsp;
  <img src="store/screenshots/5-settings.png" alt="Tables and card backs to unlock" width="23%">
</p>

## Spread On 'Em

When your hand holds a spread, the cards light up gold and one button lays it. Then the cards fly to the table.

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/screenshots/spread-hint.png" alt="Three 2s glow gold and a Spread 2s button appears"></td>
    <td align="center" width="25%"><img src="docs/screenshots/spread-flight.png" alt="The 2s lift out of the hand and arc toward the table"></td>
    <td align="center" width="25%"><img src="docs/screenshots/spread-laid.png" alt="The book of 2s sits in your tray"></td>
    <td align="center" width="25%"><img src="docs/screenshots/tonk.png" alt="Going out with an empty hand: TONK with confetti"></td>
  </tr>
  <tr>
    <td align="center"><b>1. Spot it</b><br><sub>Spreadable cards glow</sub></td>
    <td align="center"><b>2. Lay it</b><br><sub>One tap, cards take flight</sub></td>
    <td align="center"><b>3. On the table</b><br><sub>Ready for anyone to hit</sub></td>
    <td align="center"><b>4. Go out</b><br><sub>Empty hand, TONK!</sub></td>
  </tr>
</table>

## Two Ways to Play

| | **Mobile app** (`app/`) | **Web game** (repo root) |
|---|---|---|
| **Stack** | Flutter, pure Dart engine | Vanilla JavaScript, Vite |
| **Platforms** | Android, iOS | Any browser |
| **Opponents** | 7 characters with personalities and table talk | 1-3 AI players |
| **Betting** | Ante, raise, call, or fold | Ante and raise |
| **Progression** | XP, levels, unlocks, achievements, daily challenge | Win/loss stats |
| **Style** | Late-night lofi look, 3 tables, 6 card backs, lofi beat, sound, haptics | Navy and rose gold, 6 card backs |

Both run offline with no accounts, no ads, and no data collected.

## Meet the Table

Every opponent plays their own way, and talks their own talk.

| Character | Vibe | At the table |
|---|---|---|
| **Uncle Ray** | Never stops talking. Never. | Loves to raise, rarely folds |
| **Aunt Dot** | Runs the table, the kitchen, everything. | Never folds. Ever. |
| **Cousin Dre** | Quiet. Knocks early. Way too early. | Knocks on almost anything |
| **Mr. Earl** | Patient as a fishing trip. | Only knocks when he's sure |
| **Keisha** | Spread queen. | Grabs every card you throw away |
| **Lil Tre** | 19, cocky, knocks on anything. | Raises big, gets caught a lot |
| **Grandma Pearl** | Sweetest lady you know. Ruthless at the table. | Smart, aggressive, unbothered |

New players start with four of them. Level up to bring Aunt Dot, Grandma Pearl, and Cousin Dre to the table. Every line they say lives in [`app/assets/content/characters.json`](app/assets/content/characters.json), and it's kept clean: the tests fail on cursing.

## How Tonk Works

<details open>
<summary><b>The rules in 60 seconds</b></summary>

<br>

**Card values:** Ace = 1, 2 through 10 = face value, J/Q/K = 10.

- **Spreads:** books (3-4 of a rank) or runs (3+ in a row, same suit). You can also hit any spread on the table.
- **Knock:** at the start of your turn, claim the lowest hand. If anyone ties or beats you, you're caught.
- **Tonk:** empty your hand and the round is yours.
- **Initial Tonk:** get dealt 49 or 50 points and you win on the spot. Two players at once? Redeal.
- **Stock runs out:** lowest hand wins.
- **Match:** losers add their hand points to their score. First to 100 loses.
- **Betting:** everyone antes and the winner takes the pot. In the mobile app, passing on a raise means you fold and sit the round out.

</details>

## Mobile App Features

- **Fanned hand:** cards sit in your hand like real cards. Tap to pick, hold and drag to sort.
- **One-tap spreads:** spreadable cards glow gold, one button lays your best spread, and the cards fly to the table
- **Only what matters:** the action bar shows just the moves you can make right now
- **Characters with mouths:** reactions to every knock, catch, raise, and Tonk
- **Real betting:** raise, call, or fold, and the AI raises back
- **Bankroll:** chips carry between matches (1,000 buy-in, daily bonus, and a refill if you go broke). Play money only, never sold.
- **Level up:** XP every round unlocks tables, card backs, and tougher opponents
- **Daily challenge:** the same deal for everyone, every day. Keep the streak alive.
- **Achievements and stats:** ten to earn, plus your full table record
- **Lofi room:** navy and rose gold to match the web game, serif type, a soft lamp glow and film grain, frosted-glass panels, and slower, gentler motion
- **Lofi beat:** a looping chill track under the game, with its own toggle
- **Feel:** warm sound effects, haptics, card animations, and confetti when you Tonk
- **Never lose a hand:** every match saves automatically

## Getting Started

### Mobile app

Requires the Flutter SDK (3.44+) and an Android emulator or device.

```bash
cd app
flutter pub get
flutter run
```

```bash
flutter test      # engine, controller, content, and widget tests
flutter analyze
```

### Web game

Requires Node.js (v18+ recommended).

```bash
npm install
npm run dev       # http://localhost:5173
```

```bash
npm test          # Vitest
npm run lint      # ESLint
npm run build     # static build to dist/
```

## Under the Hood

```
app/                      Flutter app (Android + iOS)
  lib/engine/             Pure Dart game engine, no Flutter imports
  lib/state/              Game controller, paced AI turns, table talk
  lib/meta/               XP, levels, bankroll, daily challenge
  lib/ui/                 Screens, widgets, themes, sound and haptics
  assets/content/         The AI roster and every line they say
  tool/                   Generators for sound effects, music, the icon, and store art
  assets/fonts/           Cormorant Garamond and DM Sans (open source, bundled)
src/                      Web game
  game/                   Game logic (no DOM)
  ui/                     DOM rendering and input
styles/                   Web styles and deck themes
tests/                    Web test suites
store/                    Release kit: checklist, privacy policy, store art
docs/ai/                  Memory, roadmap, tasks, and architecture decisions
docs/screenshots/         README screenshots
```

Highlights:

- **One rulebook, two engines.** The Dart engine is a faithful port of the JS one, tested against the same cases plus a 1,000-round AI-vs-AI simulation that checks every chip and every card.
- **Seeded randomness.** The same seed replays the same game, which is how the daily challenge deals everyone the same hand.
- **Tested on a real table.** Widget tests run at a 360dp phone width, and an adb driver plays full matches on the emulator to capture animations frame by frame (the spread shots above came from it).
- **Generated, not downloaded.** The sound effects, the lofi music loop, the app icon, and the store art are all made by scripts in `app/tool/`, so every asset is ours to ship. The two fonts are open source (SIL Open Font License).

CI runs the web lint, tests, and build, plus Flutter analyze and tests, on every push and pull request to `main`.

## Shipping

The release checklist lives in [`store/README.md`](store/README.md): upload key, app bundle, Play Console answers, iOS notes, and listing copy. Tonk includes simulated gambling with play chips, so expect an 18+ rating on the App Store.

## License

MIT
