# ForexBotSim

**SIMULATION ONLY — NOT REAL TRADING.**

An on-device Android simulation of the Python forex bot's strategy and
risk engine. Press buttons, inject market conditions, and SEE exactly
when a trade is accepted and when it is rejected — with the reason.
No backend, no network, no MT5, no broker, no credentials, no
"go live" toggle. The Android manifest has **no INTERNET permission**.

## Get the APK (no Flutter install needed)

1. Push this project to GitHub (or open the repo's **Actions** tab).
2. The **Build ForexBotSim APK** workflow runs on every push/tag.
3. Open the finished run → **Artifacts** → download **ForexBotSim-apk**.
4. Unzip it to get `app-release.apk`.

## Install on Android

1. Copy `app-release.apk` to the phone.
2. Tap it. Android will ask to allow **"Install unknown apps"** for
   your file manager/browser — allow it for this install.
3. Install and open **ForexBotSim**. It works fully offline.

## Build locally (optional)

Prerequisites: Flutter SDK (stable, Dart 3.3+), Android SDK.

Note: the committed `android/` folder is an overlay (manifest, icon,
gradle config); the Gradle wrapper/MainActivity scaffold is generated
by the CI workflow. For a local build, generate it once first:

```bash
flutter create --platforms=android --org com.forexbotsim \
  --project-name forex_bot_sim /tmp/scaffold
cp -r /tmp/scaffold/android/. android/
git checkout -- android/app/src/main/AndroidManifest.xml \
  android/app/build.gradle.kts \
  android/app/src/main/res/drawable/ic_launcher.xml
flutter pub get
flutter test
flutter build apk --release
# APK: build/app/outputs/flutter-apk/app-release.apk
```

versionName 1.0.0, minSdk 24, targetSdk 34.

## Screens

1. **Simulator** — seeded candlestick chart ticking every second,
   equity/P&L, open position, Start/Pause, regime switch
   (TREND_UP / TREND_DOWN / RANGE / HIGH_VOL / NEWS_SPIKE), seed
   (default 42, repeatable), spread slider, big red KILL SWITCH.
2. **Scenarios** — one button per test scenario; each shows an
   ACCEPTED/REJECTED card + SnackBar with the exact rule and reason.
3. **Trade Log** — every decision with timestamp, symbol, direction,
   entry, SL, TP, lots, risk %, status and reason.
4. **About** — what each rejection means + "Reset all state"
   (type `RESET` to confirm; this is the only way to clear the kill
   switch and drawdown circuit breaker).

Strategy mirrors the Python bot: EMA50/EMA200 crossover on H1,
BUY if RSI(14) < 70 and ADX(14) > 25, SELL if RSI > 30 and ADX > 25,
SL = 1.5 × ATR(14), TP = 2 × SL distance, exit on opposite crossover
or SL/TP. Risk rules are hard-coded: 1% risk/trade, max 1 position,
2% aggregate risk, 3% daily loss, 10% drawdown breaker, 2.0 pip max
spread, 2.0 pip max slippage, 5s stale tick, 21:55–22:10 UTC +
weekend session block, duplicate signal key rejection (incl. A-B-A
replay), notional cap equity × 10, lots rounded DOWN to 0.01.

## The 14 scenarios

| # | Scenario | Expected outcome |
|---|----------|------------------|
| 1 | Normal BUY signal | FILLED, lots/risk/SL/TP shown |
| 2 | Same signal twice | REJECTED_DUPLICATE — duplicate signal key |
| 3 | Spread spike to 8 pips | REJECTED_SPREAD — spread 8.0 exceeds max 2.0 |
| 4 | Stale tick (10s old) | REJECTED_STALE |
| 5 | Rollover 22:00 UTC | REJECTED_SESSION |
| 6 | Lose 3% today | REJECTED_DAILY_LOSS |
| 7 | Drawdown 10% | REJECTED_DRAWDOWN + red banner |
| 8 | Price moved 3 pips against signal | REJECTED_SLIPPAGE |
| 9 | KILL SWITCH then BUY | BLOCKED_KILLED |
| 10 | Open a 2nd position | REJECTED_MAX_POSITIONS |
| 11 | Partial fill 50% | PARTIAL, real filled volume, remainder NOT retried |
| 12 | Tiny ATR / huge lots | FILLED with lots capped by equity × 10 notional |
| 13 | A-B-A signal replay | REJECTED_DUPLICATE |
| 14 | Win then lose sequence | Equity updates; daily counter resets next UTC day |

## What this simulator does NOT cover

Real-MT5 behaviours still requiring a Windows DEMO run of the real bot:
actual broker filling modes (FOK/IOC/RETURN) and retcodes, real
spread/swap/commission, broker-side partial fills and PLACED/UNCERTAIN
reconciliation, stops/freeze levels, broker timezone offset/DST,
order_check/order_send responses, disconnect/reconnect behaviour, and
real tick staleness. The simulator proves the *decision logic* only.
