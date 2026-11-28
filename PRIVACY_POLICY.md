# Operation Skyfall — Google Play Store Listing Kit

Everything needed for the Play Console **Main store listing**, plus the answers for the app-content forms. Every image in this folder is a frame rendered by the actual game (real battlefields, enemies, weapons and HUD). None are mock-ups.

---

## 1. App details

| Field | Value | Limit |
|---|---|---|
| **App name** | Operation Skyfall: Drone War | 28 / 30 |
| **Package** | `com.skyfall.operations` | fixed after the first upload |
| **Default language** | English (United States), en-US | |
| **App or game** | Game | |
| **Category** | Action (alternative: Simulation) | |
| **Free or paid** | Free | |
| **Contains ads** | No | |
| **In-app purchases** | No | |
| **Tags (pick up to 5)** | Action, Shooter, Flight, Military, Offline | |

### Short description (79 / 80)

```
Fly 9 combat drones across 8 battlefields. Offline drone warfare & local co-op.
```

### Full description (2,044 / 4,000)

```
Take command of a combat drone squadron and fight across eight hostile battlefields in OPERATION SKYFALL, a fully offline 3D drone combat game built for modern Android phones.

★ 9 COMBAT DRONES
From the agile Scout to the stealth Specter, each airframe flies differently. Pick interceptors for dogfights, heavy gunships for armour, or strike fighters for deep bombing runs. Upgrade armour, speed, firepower and agility as you climb the ranks.

★ 16 WEAPONS
Cannons, railguns, flak, pulse lasers, air-to-air and air-to-ground missiles, swarm missiles, EMP missiles, cluster bombs and bunker-busting penetrators. Every weapon has its own role: some pierce, some burst, some stun electronics.

★ 8 BATTLEFIELDS
Desert, mountain passes, coastal naval base, dense urban combat, night operations, arctic tundra, jungle river delta and an active volcanic caldera.

★ 20 MISSIONS, 12 MISSION TYPES
Strike targets, survive waves, defend positions, escort allies, hunt a boss, win air superiority, fly a gauntlet of gates against the clock, infiltrate without being detected, intercept convoys, and rescue downed pilots under fire.

★ EARN YOUR ARSENAL
Earn credits, tech points and pilot XP in every mission, then spend them in the hangar to unlock new drones, weapons and upgrades.

★ LOCAL CO-OP
Fly together on the same Wi-Fi or a phone hotspot. One phone hosts, the other joins with a short room code. No servers, no accounts.

★ YOUR CONTROLS, YOUR WAY
• Touch controls you can move and resize anywhere on screen
• Global control-size setting, from 60% to 140%
• 5-gear throttle with big SPEED + / – buttons
• Full gamepad support (Xbox, PlayStation and Bluetooth/USB controllers) with press-to-bind button remapping, vibration and correct button prompts

★ BUILT FOR YOUR PHONE
Optimised for flagship Android devices, with quality presets and 30 / 60 / 120 FPS options.

★ PLAY OFFLINE, NO ADS, NO TRACKING
Single-player needs no internet connection. Optional local co-op exchanges your display name and live gameplay state directly between two phones on the same Wi-Fi or hotspot. No game server or account is used. Your progress stays on your device.

Arm up, pilot. The sky is yours.
```

### Release notes for version 1.0 (≤500)

```
First release of Operation Skyfall:
• 9 drones, 16 weapons, 8 battlefields, 20 missions
• Hangar progression with credits, tech points and upgrades
• Local Wi-Fi / hotspot co-op
• Movable, resizable touch controls + full gamepad support
```

---

## 2. Graphic assets (all in `docs/playstore/`)

| Asset | File | Play requirement | Status |
|---|---|---|---|
| **App icon** | `icon_512.png` | 512 × 512 PNG (32-bit), ≤1 MB | Brand emblem (Branding/AppIcons/app_icon_512.png), RGB, full-bleed; the same art is the Android adaptive launcher icon |
| **Feature graphic** | `feature_graphic.png` | 1024 × 500 PNG/JPG, no alpha | Real Desert battle render + brand wordmark, RGB (no alpha) |
| **Phone screenshots** | `screenshots/01_…png` to `08_…png` | 2–8 images, 16:9, ≥1080 px for game promotion | Eight 1920 × 1080 gameplay frames with the HUD |
| Extra screenshots (hangar, missions, menu) | `extra/UI_Hangar.png`, `extra/UI_MissionSelection.png`, `extra/UI_MainMenu.png` | optional, can replace any of the 8 | Real menu screens |
| 7" / 10" tablet screenshots | reuse the same 1920 × 1080 set | optional | |
| Promo video | YouTube URL | optional | Not made: needs a recording uploaded to YouTube |

**Suggested screenshot order** (the first three are the ones most people see):
1. `01_desert_strike`: missiles and tracers on a desert base
2. `02_urban_assault`: city combat
3. `03_night_ops`: night mission
4. `06_volcanic_caldera`
5. `05_arctic_intercept`
6. `04_mountain_pass`
7. `07_jungle_delta`
8. `08_coastal_base`

---

## 3. App content forms (Policy → App content)

| Form | Answer |
|---|---|
| **Privacy policy URL** | The public URL of `PRIVACY_POLICY.md`, e.g. `https://github.com/<owner>/OperationSkyfall/blob/main/PRIVACY_POLICY.md`, after it is pushed |
| **Ads** | No, the app does not contain ads |
| **App access** | All functionality is available without special access (no login) |
| **Content rating (IARC questionnaire)** | Category: Game. Violence: yes, combat against vehicles and aircraft; no blood, gore, or harm to realistic humans shown. Sexuality, language, drugs, gambling: none. User interaction: no chat; local co-op only. Expected result: PEGI 12 / ESRB Teen / IARC 12+ |
| **Target audience** | 13 and over (avoids the Families policy; the game is military-themed) |
| **News app** | No |
| **Data safety** | **No data collected, no data shared.** Data encrypted in transit: not applicable (no data leaves the device apart from local co-op gameplay packets between the players' own phones). Users can request deletion: data is local; uninstall or Settings → Reset deletes it |
| **Government app** | No |
| **Financial features** | None |
| **Health** | None |

---

## 4. Release checklist (things Play requires before publishing)

1. **Android App Bundle (.aab)**, not an APK. Play only accepts AABs for new apps. The build script needs an upload keystore to sign it (see the next item).
2. **Upload key.** Create a keystore once and back it up; you will need it for every future update. Enrol in **Play App Signing** (the default), and Google holds the final signing key.
3. **Target API level.** New apps must target the latest required Android API level. The build targets the highest SDK installed ("Auto"). Check the level shown in Play Console after uploading.
4. **New personal developer accounts:** Google requires a **closed test with at least 12 testers for 14 days** before you can apply for production access.
5. **Contact email** (shown publicly on the listing): **appworks.dheeraj@gmail.com**, also in `PRIVACY_POLICY.md`.
6. Version name `1.0`, version code `1`. Increase the version code on every upload.
