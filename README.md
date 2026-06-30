ATLAS.AI

Autonomous Agent for Atlas Earth

⚠️ DISCLAIMER: This software automates Atlas Earth and uses GPS spoofing, which very likely violates the game's Terms of Service. Your account may be suspended or permanently banned. Use at your own risk. For educational and research purposes only.

---

Overview

ATLAS.AI is a fully autonomous, self-improving software agent that plays Atlas Earth — a location-based mobile game where players purchase virtual land parcels that generate passive rent.

The bot replaces manual play entirely:

· Watches the game through the phone's screen using computer vision
· Trains its own machine learning model on observed data
· Autonomously buys plots, upgrades them, watches ads for rewards
· Participates in time-limited events
· Sweeps the country for rare collectible diamonds

Everything runs locally on your Android device — no cloud server, no root access required.

---

Features

🧠 Self-Training AI

· Starts with zero knowledge, earns autonomy through evidence
· Logistic regression model implemented in pure NumPy (32-bit ARM compatible)
· Four-tier fallback system: Primary Model → SQLite Rules → Groq API (optional) → Scikit-learn
· Unlocks autonomous purchasing only after proven accuracy (≥85%)

👁️ Computer Vision

· OpenCV template matching + Tesseract OCR
· Zero hardcoded screen assumptions
· Interactive calibration wizard for template capture

🎮 Full Game Automation

· Plot buying with rarity prediction
· Legendary upgrades (2500 AB)
· Ad-watching for rent boost
· Rent conversion during bonus events
· Diamond Hunt event participation

💎 Diamond Hunter

· GPS-spoofed sweep across South Africa
· Four coverage strategies: Grid Sweep, Road Following, City Hopping, Random Walk
· Realistic movement simulation (driving, walking, jogging, e-scooter)
· Mutual exclusion with standard autopilot

📊 Human-Behaviour Simulation

· Gaussian delays between actions
· Curved swipe paths with pixel jitter
· Randomised scan intervals
· Daily operating limits

🔍 Full Auditability

· Every decision logged with confidence score and reasoning
· ROI tracked against real outcomes
· SQLite persistence with 12 tables
· REST API (35 endpoints) for monitoring and control

---

System Requirements

Hardware

· Android device (tested on Hisense V82 Pro)
· armv71 32-bit architecture

Software

· Android 8.0+
· Wireless Debugging enabled
· ADB (Android Debug Bridge)
· Python 3.7+

Dependencies

· OpenCV (headless)
· Tesseract OCR
· Flask
· NumPy
· Pillow
· Groq (optional)
· Scikit-learn (optional)

---

Quick Installation

1. Extract and Install

```bash
unzip ATLAS.AI.zip -d /ATLAS.AI
cd /ATLAS.AI
bash install.sh
```

The installer auto-detects armv7l architecture and installs all required dependencies.

2. Enable Wireless Debugging

On your phone:

```
Settings → Developer Options → Wireless Debugging → ON
```

Note the IP and port displayed.

3. Connect ADB

```bash
adb connect 192.168.1.10:5555
adb devices
```

4. Grant Mock Location Permission (for Diamond Hunter)

```bash
adb shell appops set com.atlasreality.atlasearth android:mock_location allow
adb shell settings put secure mock_location 1
```

5. Start ATLAS.AI

```bash
nohup python3 atlas_app.py > logs/atlas.log 2>&1 &
echo $! > logs/atlas.pid
```

---

Architecture

ATLAS.AI is built from 16 independent Python modules, each with a single clear responsibility:

Module Lines Responsibility
atlas_db.py 436 SQLite persistence — observations, plots, decisions, sessions
atlas_adb.py 264 ADB wrapper — tap, swipe, screencap, app launch
atlas_humanizer.py 81 Gaussian delays, pixel jitter, curved swipe paths
atlas_vision.py 459 OpenCV template matching + Tesseract OCR, number parsing
atlas_brain.py 483 4-tier self-training ML model with autonomous-mode gating
atlas_actions.py 520 High-level UI flows — buy, upgrade, boost, popup dismissal
atlas_map.py 282 GPS coordinate extraction and geographic clustering
atlas_scheduler.py 389 Operating windows, daily limits, burst detection
atlas_roi_tracker.py 480 Ground-truth outcome labelling fed back into training
atlas_calibration.py 678 Browser-based interactive template capture wizard
atlas_pilot.py 350 Main autopilot orchestration loop
atlas_boost.py 365 Ad-watch rent boost automation
atlas_events.py 369 Rent Conversion Bonus + Diamond Hunt event automation
atlas_upgrade.py 364 Rarity progression tracking (Common→Legendary)
atlas_diamond_hunter.py 899 South Africa-wide GPS-spoofed diamond collection
atlas_app.py 606 Flask dashboard + 35 REST API routes

Data Flow

```
Screen Capture → Vision/OCR → Decision Brain → Humanised Actions → SQLite
```

---

Bot State Machine

Every scan cycle follows the same sequence:

1. Dismiss popups — clear Daily Login Bonus, purchase results, onboarding
2. Navigate to map — ensure MAP tab is active
3. Read balance — OCR virtual rent balance
4. Read Atlas Bucks — OCR spendable currency count
5. Open plot card — discover and tap a plot tile
6. Scrape confirmation card — OCR rent_per_sec from "BUY THIS LAND?" card
7. Infer rarity — match against known rarity rent values
8. Get coordinates — extract real-world GPS coordinates
9. Add observation — persist to SQLite regardless of outcome
10. Brain predict — 4-tier model returns confidence + buy_signal
11. Decision:
    · If buy_signal AND mode=autonomous AND bucks>=100 AND scheduler allows → BUY
    · If bucks >= 2500 → attempt Legendary upgrade
    · Otherwise → OBSERVE / SKIP / GATED
12. Maybe retrain — every 10 new observations
13. Sleep — randomised interval (210-420 seconds), repeat

---

Game Economics

Currencies

· Virtual Rent: USD-denominated, accrues passively from owned plots
· Atlas Bucks (AB): Spendable purchase currency, earned through ads, events, and rent conversion

Rarity Tiers

Rarity Rent Multiplier Probability
Common 1.0x ~55%
Rare 1.6x ~25%
Epic 2.2x ~15%
Legendary 4.0x ~5%

Key Costs

Item Cost
Plot purchase 100 AB
Legendary upgrade 2,500 AB
Ad watch reward 1 AB (South Africa rate)
Rent conversion 33 AB per $1
Cash-out threshold $5.00 USD
Boost duration 1 hour per ad
Max boost stacking 6 boosts/day

Annual Rent Projection (per plot, 100 AB cost basis)

· Common: ~$0.035
· Rare: ~$0.056
· Epic: ~$0.077
· Legendary: ~$0.139

---

Diamond Hunter

Coverage Strategies

Strategy Method Coverage
Grid Sweep Serpentine pattern, 0.05° step 83,640 cells across SA
Road Following 7 major highways (N1,N2,N3,N4,N14,N17,R21) All metro-connecting routes
City Hopping 33 major SA cities, 3km local radius All provincial capitals + key towns
Random Walk Weighted random distance (50m–5km) Fills gaps between structured sweeps

Movement Profiles

Movement between positions is interpolated through five speed profiles, weighted toward realistic transport patterns:

· Driving (35%) — 60-120 km/h
· Highway (25%) — 100-140 km/h
· Walking (15%) — 3-6 km/h
· Jogging (10%) — 6-12 km/h
· E-Scooter (15%) — 15-30 km/h

⚠️ Important: The Diamond Hunter and standard plot-buying autopilot cannot run simultaneously — both require exclusive control of the device's GPS. ATLAS.AI enforces mutual exclusion at the code level.

---

REST API Reference

Core Control

Method Endpoint Description
GET / Web dashboard
GET /api/status Full system status JSON
GET /api/start Start autopilot
GET /api/stop Stop autopilot
GET /api/log Last 40 log lines
GET /api/readiness Brain readiness breakdown
POST /api/train Force immediate training cycle
POST /api/mode/<mode> Set observation
POST /api/config Update any config key

Data & History

Method Endpoint Description
GET /api/plots All owned plots
GET /api/decisions Last 20 buy/skip decisions
GET /api/model_history Past 10 training runs
GET /api/roi_summary ROI tracker ground-truth labels

Scheduler

Method Endpoint Description
GET /api/scheduler Operating window + daily limit status
POST /api/scheduler/config Update scheduler settings

Boost & Events

Method Endpoint Description
GET /api/boost/status Current boost timer + bucks earned
POST /api/boost/now Force boost cycle
GET /api/boost/log Boost manager log
GET /api/events/status Event monitor status
POST /api/events/scan Force events tab scan
GET /api/events/log Events log

Upgrade

Method Endpoint Description
GET /api/upgrade/status Rarity breakdown of portfolio
POST /api/upgrade/run Run eligible upgrades

Diamond Hunter

Method Endpoint Description
GET /api/hunter/status Position, diamonds, distance
POST /api/hunter/start Begin SA-wide sweep
POST /api/hunter/stop Stop + return GPS home
GET /api/hunter/log Hunter activity log
GET /api/hunter/diamonds Diamond collection history
POST /api/hunter/reset_home Manual GPS reset

Calibration

Method Endpoint Description
GET /calibrate Interactive template wizard
GET /calibrate/screenshot Live screenshot for cropping
POST /calibrate/crop Save cropped template
GET /calibrate/status Template completion status
GET /api/templates Required vs present templates
GET /api/adb_connect Reconnect ADB

---

Calibration Wizard

Visit http://localhost:5000/calibrate in your phone's browser.

1. Tap Capture Live Screenshot to grab the current screen
2. Select a template from the dropdown (e.g., 'plot_tile')
3. Drag a rectangle on the screenshot around that UI element
4. Tap Save Template — the system validates match confidence instantly
5. Repeat for every required template shown in the status list
6. Once all critical templates are green, the bot can operate fully

Required Templates

Template What to Capture
plot_tile.png An unowned grey plot tile on the map
buy_land_button.png Orange "BUY LAND" button on map screen
buy_land_confirm.png Green "BUY LAND" on confirmation card
continue_button.png "CONTINUE" on post-purchase screen
close_button.png X close icon on any popup
login_bonus_close.png X on Daily Login Bonus popup
boost_rent_button.png Gold "BOOST RENT" top-right button
watch_ad_button.png "GO!" next to Watch An Ad in EARN tab
legendary_upgrade_banner.png Legendary upgrade banner in Shop
map_tab.png / earn_tab.png / shop_tab.png Bottom navigation icons
diamond_icon.png Diamond collectible icon on map

---

Configuration Reference

Key Default Effect
scan_interval 300 Base seconds between scans (randomised ±)
min_observations 50 Required before training begins
min_training_cycles 3 Required before autonomous unlock
confidence_threshold 0.85 Model accuracy required to unlock
sched_window_start/end 8/23 Daily operating hours
sched_daily_scan_limit 48 Max scans per day
sched_daily_buy_limit 10 Max purchases per day
legendary_upgrade_cost_ab 2500 Cost to upgrade a plot to Legendary
hunter_grid_step_deg 0.05 Diamond Hunter grid resolution
upgrade_reserve_bucks 200 Bucks kept in reserve, not spent on upgrades

---

Daily Operation

Day 1

· Calibrate templates using the wizard
· Start the bot — it scans only (Observation Mode)
· Watch the Brain Readiness bars fill

Day 2-3

· Likely crosses 50 observations + 3 training cycles
· If accuracy hits 85%, mode auto-switches to AUTONOMOUS

Ongoing

· Bot buys, upgrades, watches ads for boost
· Runs Rent Conversion Bonus when active
· Monitors Diamond Hunt spin

Weekly Review

· Check /api/roi_summary to see ground-truth performance vs predicted confidence

---

Command Reference

ADB Commands

Command Description
adb connect <IP>:5555 Connect to phone wirelessly
adb devices List connected devices
adb kill-server && adb start-server Restart stuck ADB server
adb -s <IP>:5555 shell Open device shell

Launch Commands

Command Description
python3 atlas_app.py Foreground (see logs live)
nohup python3 atlas_app.py > logs/atlas.log 2>&1 & Background
tail -f logs/atlas.log Follow live log
kill $(cat logs/atlas.pid) Stop background process

Database Inspection

Command Description
sqlite3 atlas_ai.db Open SQLite shell
SELECT COUNT(*) FROM observations; Count observations
SELECT * FROM model_metrics ORDER BY id DESC; Training history
SELECT rarity, COUNT(*) FROM plots GROUP BY rarity; Portfolio breakdown

Quick API Calls

Command Description
curl http://localhost:5000/api/status Full status
curl -X POST http://localhost:5000/api/train Force training
curl http://localhost:5000/api/hunter/status Diamond hunter status
curl -X POST http://localhost:5000/api/hunter/start Start GPS sweep

---

Troubleshooting

Problem Solution
ADB not connecting Check phone IP, enable Wireless Debugging, tap Allow on phone
Bot stuck in Observation Mode Either wait for readiness OR press Autonomous on dashboard manually
Template not found in logs Recapture via /calibrate. Crop tighter around just the icon/button
OCR misreads balance/rent Use the ROI calibration tool inside /calibrate to fix the crop region
Diamond Hunter GPS not moving Confirm mock location permission granted (see Installation, Step 4)
Hunter and pilot both refuse to start Only one can run at a time — stop the other first
Upgrade never triggers Check atlas_bucks_balance >= 2500 + upgrade_reserve_bucks
Flask port 5000 in use kill $(lsof -t -i:5000) then restart

---

Safety & Risk Mitigation

⚠️ Account Risks

· Automating Atlas Earth likely violates Terms of Service
· GPS spoofing carries the highest detection risk
· Your account may be suspended or permanently banned

🔒 Recommended Practices

· Keep scan interval at 300+ seconds — never run the buy pilot 24/7
· Test on a throwaway account before risking your main account
· Time-box Diamond Hunter sessions — not continuously for days
· Recapture templates after every Atlas Earth app update
· Monitor logs regularly — ADB can silently disconnect

📊 Built-in Safeguards

· Confidence threshold gates autonomous purchasing
· Daily scan and buy limits
· Operating hours window
· Reserve bucks buffer prevents overspending
· Mutual exclusion between hunter and pilot
· Manual override available via dashboard at any time

---

License

This software is provided for educational and research purposes only.

Author: Francois Nel

Disclaimer: The author accepts no liability for account suspension, data loss, or any other consequence of running this software.

---

Quick Start Summary

```bash
# 1. Unzip and install
unzip ATLAS.AI.zip -d /ATLAS.AI
cd /ATLAS.AI
bash install.sh

# 2. Enable Wireless Debugging on phone
# Settings → Developer Options → Wireless Debugging → ON

# 3. Connect ADB
adb connect 192.168.1.10:5555

# 4. Grant mock location permission
adb shell appops set com.atlasreality.atlasearth android:mock_location allow
adb shell settings put secure mock_location 1

# 5. Start the bot
nohup python3 atlas_app.py > logs/atlas.log 2>&1 &
echo $! > logs/atlas.pid

# 6. Open dashboard
# http://localhost:5000

# 7. Calibrate templates
# http://localhost:5000/calibrate
```

---

Remember: This tool is for educational purposes. Use responsibly and at your own risk.
