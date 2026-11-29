<div align="center">

<img src="Branding/Logos/logo_horizontal.png" width="620" alt="Operation Skyfall"/>

# OPERATION SKYFALL

### Offline 3D military drone combat for Android

**12 drones · 16 weapons · 10 battlefields · 12 game modes · 24 missions · 2-player local co-op · no internet required**

![Unity](https://img.shields.io/badge/Unity-6000.6.10f1-000000?logo=unity&logoColor=white)
![URP](https://img.shields.io/badge/URP-17.6-2b6cb0)
![Platform](https://img.shields.io/badge/Android-ARM64%20·%20Vulkan%20·%20GLES3-3ddc84?logo=android&logoColor=white)
![Backend](https://img.shields.io/badge/IL2CPP-min%20API%2028-orange)
![Offline](https://img.shields.io/badge/100%25-offline-success)
![Tests](https://img.shields.io/badge/edit--mode%20tests-885%20passed-brightgreen)
![C#](https://img.shields.io/badge/C%23-24k%20lines-512bd4?logo=csharp&logoColor=white)

<img src="docs/media/clip_desert_strike.gif" width="820" alt="Real gameplay: a strike run on a desert compound"/>

*Real gameplay, captured frame by frame from the running game: live HUD, live enemies, real cannon fire and missiles. No mock-ups.*

</div>

---

> This repository holds the public documents and media for Operation Skyfall. Build and project-layout notes below refer to the game's source project.

## 📹 Recorded on a Samsung Galaxy S25 Ultra

Screen recordings of the 29 November build running on the phone. Touch input was scripted from a PC over USB. The recordings have no sound.

<table>
<tr>
<td align="center"><img src="docs/media/phone_desert_s25ultra.gif" width="420" alt="Phone recording: desert mission"/><br/><b>Desert</b>: Operation Desert Viper, SF-12 B1 Spirit<br/><a href="docs/media/phone_desert_s25ultra.mp4">▶ 45-second video</a></td>
<td align="center"><img src="docs/media/phone_night_s25ultra.gif" width="420" alt="Phone recording: night mission"/><br/><b>Night</b>: Titan Skyfall Command, SF-12 B1 Spirit<br/><a href="docs/media/phone_night_s25ultra.mp4">▶ 45-second video</a></td>
</tr>
</table>

---

## 🎬 Real gameplay

Every image and clip below comes from the game actually running: real missions, real enemies, the real HUD. They are captured by `SkyfallStoreMedia`, which plays a mission in each battlefield and records what the player sees.

<table>
<tr>
<td align="center"><img src="docs/media/clip_urban_assault.gif" width="420"/><br/><b>Urban assault</b>: wave defence over the city</td>
<td align="center"><img src="docs/media/clip_night_ops.gif" width="420"/><br/><b>Night ops</b>: boss hunt under the Milky Way</td>
</tr>
<tr>
<td align="center"><img src="docs/media/clip_volcanic_caldera.gif" width="420"/><br/><b>Volcanic caldera</b>: strike run over lava fields</td>
<td align="center"><img src="docs/media/clip_desert_strike.gif" width="420"/><br/><b>Desert strike</b>: cannon + missile on a supply convoy</td>
</tr>
</table>

### Gameplay stills (1920 × 1080, HUD on)

| | |
|---|---|
| <img src="docs/media/gameplay_desert_strike.jpg" width="430"/><br/>**Desert**: SF-08 Warhawk, target destruction | <img src="docs/media/gameplay_urban_assault.jpg" width="430"/><br/>**Urban**: SF-03 Titan, eliminate waves |
| <img src="docs/media/gameplay_night_ops.jpg" width="430"/><br/>**Night ops**: SF-04 Ghost, boss encounter | <img src="docs/media/gameplay_mountain_pass.jpg" width="430"/><br/>**Mountain**: SF-07 Valkyrie |
| <img src="docs/media/gameplay_arctic_intercept.jpg" width="430"/><br/>**Arctic**: SF-06 Raptor interceptor | <img src="docs/media/gameplay_volcanic_caldera.jpg" width="430"/><br/>**Volcanic**: SF-09 Specter |
| <img src="docs/media/gameplay_jungle_delta.jpg" width="430"/><br/>**Jungle delta**: SF-05 Apex | <img src="docs/media/gameplay_coastal_base.jpg" width="430"/><br/>**Coastal base**: SF-02 Reaper |

---

## 💰 Earn your arsenal

<table>
<tr>
<td align="center"><img src="docs/playstore/extra/UI_Hangar.png" width="420"/><br/><b>Hangar</b>: buy, upgrade and equip</td>
<td align="center"><img src="docs/playstore/extra/UI_MissionSelection.png" width="420"/><br/><b>Missions</b>: campaign selection</td>
</tr>
</table>

Progression runs on what you earn in battle:

- **Credits, tech points and pilot XP** come from every mission. Mission 1 pays 2,500 CR, and later missions pay more. Star ratings and bonus objectives add extra.
- **Drones** cost 4,000 to 72,000 CR and need a minimum pilot level. You start with the SF-01 Falcon Scout; the SF-12 B1 Spirit needs level 15 and 72,000 CR. Paint schemes are bought with credits too.
- **Weapons** are bought individually and equipped in the hangar. **Upgrades** (armour, speed, firepower, agility) cost credits plus tech points per level.
- **Missions** unlock as you complete the campaign.
- **Developer mode:** a private 16-character code (Settings → Developer code) unlocks everything on one device, for testing. Only a salted SHA-256 hash ships in the game; turning it off returns to your real earned progress.

---

## 📱 Running on a real phone

<div align="center">
<img src="docs/media/phone_gameplay_s25ultra.png" width="900" alt="Gameplay screenshot from a Samsung Galaxy S25 Ultra"/>

*Unedited screenshot from a **Samsung Galaxy S25 Ultra** (Adreno, Vulkan) running the release APK: radar, hull/boost, objective tracker, lock-on reticle, target markers with range, floating flight stick and the right-thumb weapon arc.*
</div>

---

## 🛩️ The fleet: 12 player drones

<div align="center">
<img src="docs/media/trailer_battlefields.gif" width="720" alt="Flyover of eight of the battlefields"/>

*In-engine flyover of eight of the ten battlefields: Desert → Mountain → Coastal → Urban → Night Ops → Arctic → Jungle → Volcanic.*
</div>


<div align="center">
<img src="docs/media/turntable_drones.gif" width="640" alt="Turntable of the first nine player drones"/>
<br/>
<img src="docs/media/lineup_drones.jpg" width="900" alt="The first nine drones on the desert flight line"/>
</div>

SF-01 to SF-11 are original procedural airframes; SF-12 B1 Spirit is an imported model (the turntable and line-up above show the first nine). Drones have **separate moving parts** such as rotors, nacelles, weapon-bay doors and sensor turrets, and weapons fire from their own mounts.

| # | Drone | Class | Hull | Top speed | Signature move |
|---|---|---|---|---|---|
| 01 | **SF-01 Falcon Scout** | Scout | 450 | 95 | Agile ducted quadcopter, gimbal sensor, widest radar sweep |
| 02 | **SF-02 Reaper Strike** | Tactical strike | 650 | 82 | Hexacopter with pivoting nose gun, 25 % faster missile lock |
| 03 | **SF-03 Titan Dreadnought** | Heavy combat | 1100 | 66 | Coaxial octocopter, belly turret, +25 % damage |
| 04 | **SF-04 Ghost Shadow** | Stealth | 550 | 92 | Faceted flying wing, buried lift fans, −45 % detection |
| 05 | **SF-05 Apex Predator** | Advanced attack | 900 | 108 | Tilt-rotor gunship, nacelles tilt with airspeed, boost ×2.0 |
| 06 | **SF-06 Raptor Interceptor** 🆕 | Interceptor | 600 | **125** | Canard-delta jet, ventral lift fan, boost ×2.1, fastest in the fleet |
| 07 | **SF-07 Valkyrie** 🆕 | Air superiority | 780 | 112 | Forward-swept wing, twin root fans, railgun + swarm missiles, 5 flares |
| 08 | **SF-08 Warhawk** 🆕 | Strike fighter | 1000 | 92 | Twin-boom, 4 tilting ducted fans, **6 pylons**, cluster bombs |
| 09 | **SF-09 Specter Nighthawk** 🆕 | Electronic warfare | 700 | 104 | Blended wing, jamming pods, **−60 % radar signature**, EMP missiles |
| 10 | **SF-10 Tempest** | Compound gunship | 1250 | 84 | Coaxial rotors, ducted pusher fan, chin turret, twin rocket pods |
| 11 | **SF-11 Warden** | Joined-wing jet | 820 | 120 | Box wing, vectoring tip fans, internal bay |
| 12 | **SF-12 B1 Spirit** | Stealth bomber | 1100 | 108 | Flying wing, **−65 % radar signature**, heavy ordnance |

---

## 💥 Arsenal: 16 weapons

Guns live on the **primary** slot; ordnance on the **secondary**. Swap both in flight.

| Weapon | Slot | What makes it special |
|---|---|---|
| 20 mm Vulcan Cannon | Primary | Rapid-fire, reliable all-rounder |
| 30 mm GAU Heavy Gatling | Primary | HE/AP rounds that shred armour |
| **EM-9 Railgun** 🆕 | Primary | Hypervelocity slug, no drop, **pierces up to 3 targets in a line** |
| **35 mm Airburst Flak** 🆕 | Primary | **Proximity fuze**: bursts next to aircraft, so near misses still hit |
| **Helios Pulse Laser** 🆕 | Primary | 1,600 m/s energy pulses; **overheats** instead of reloading |
| **Dragonfire 25 mm Incendiary** 🆕 | Primary | Sets targets **on fire**: 22 dmg/s for 4 s |
| Hydra-70 Rocket Pod | Secondary | Unguided salvo, area saturation |
| AGM Strike Missile | Secondary | Lock-on guided, hits everything |
| Viper AAM | Secondary | Agile dogfight missile, air targets only |
| Thunder Glide Bomb | Secondary | 900-damage free-fall bomb |
| **Scatterhawk Cluster Bomb** 🆕 | Secondary | Opens 45 m up and **blankets the area with 12 bomblets** |
| **Hive Swarm Missiles** 🆕 | Secondary | **4 mini-missiles per salvo, each picks its own target.** No lock needed |
| **Nemesis EMP Missile** 🆕 | Secondary | **Disables** every hostile in 28 m for 7 s (no movement, no fire) |
| **Mole Bunker Buster** 🆕 | Secondary | 1,700 dmg hardened penetrator, ignores armour |
| **Spear Top-Attack Missile** 🆕 | Secondary | **Climbs, then dives** onto thin roof armour |
| **Inferno Thermobaric Rockets** 🆕 | Secondary | Wide fuel-air blast that leaves everything **burning** |

Plus **flares** that genuinely decoy incoming enemy missiles.

---

## 🌍 Battlefields: 10 theatres built at runtime

Every battlefield is generated at runtime: heightfield terrain, roads, an objective plateau, imported and procedural props, colliders, water, lighting, fog and post-processing. Most use real HDRI skies; the volcano keeps a procedural ash sky on purpose.

| | |
|---|---|
| <img src="docs/media/battlefield_Desert.jpg" width="430"/><br/>**Al-Khatim Desert**: dunes, sandstone mesas, oasis, hostile compound | <img src="docs/media/battlefield_Mountain.jpg" width="430"/><br/>**Kharan Ridge**: snow-capped granite, pine forest, relay mast |
| <img src="docs/media/battlefield_CoastalBase.jpg" width="430"/><br/>**Harbor Citadel**: piers, cargo ships, cranes, island airstrip | <img src="docs/media/battlefield_UrbanCombat.jpg" width="430"/><br/>**Sector Meridian**: city grid, towers, ruins, wrecked streets |
| <img src="docs/media/battlefield_NightOps.jpg" width="430"/><br/>**Blackout Corridor**: moonlit valley, floodlit refinery, searchlights | <img src="docs/media/battlefield_ArcticTundra.jpg" width="430"/><br/>**Frostline Expanse** 🆕: polar twilight, ice ridges, research station |
| <img src="docs/media/battlefield_JungleDelta.jpg" width="430"/><br/>**Viper River Delta** 🆕: meandering river, stilt village, gunboats | <img src="docs/media/battlefield_VolcanicCaldera.jpg" width="430"/><br/>**Ashfall Caldera** 🆕: active volcano, glowing lava rivers, geothermal plant |

Two more are not pictured: **Redwall Canyon** (terraced badlands, mine and trestle) and **Glen Corran Valley** (fields, brick villages, bridges and an estate).

---

## 🎯 12 game modes · 24-mission campaign

| Mode | How you win | Missions |
|---|---|---|
| Target Destruction | Destroy every marked target | Desert Viper, Mountain Fortress, Coastal Embargo, Iron Quarry |
| Enemy Waves | Survive and clear every wave | Canyon Intercept, Urban Firestorm |
| Convoy Escort | Keep a friendly truck alive to the depot | Iron Convoy |
| Base Defence | Hold the command post until evacuation | Island Defense Protocol, Glen Defender |
| Timed Survival | Stay alive until extraction | Skyscraper Siege |
| Reconnaissance | Loiter over each site until the scan completes | Shadow Reconnaissance |
| Boss Encounter | Destroy the boss aircraft | Titan Skyfall Command, Highland Hammer |
| **Air Superiority** 🆕 | Shoot down N aircraft; ground kills don't count | Frostbite Air War, Meridian Dogfight |
| **Gauntlet Run** 🆕 | Thread glowing gates in order against the clock (each gate adds time) | Caldera Gauntlet, Kharan Ridge Run, Redwall Run |
| **Stealth Infiltration** 🆕 | Destroy targets while a **detection meter** tracks enemy sensors. Fly low, don't boost. The alarm launches interceptors and starts a countdown | Silent Frost, Ghost Protocol |
| **Convoy Intercept** 🆕 | Stop an armoured column before **any** vehicle reaches the exit | River of Steel, Sand Serpent |
| **Search & Rescue** 🆕 | Hover **under 50 m and below 30 m/s** over downed pilots to winch them up, then return to the LZ | Delta Lifeline, Ashfall Rescue |

Every mission awards 1–3 stars (objective · hull above 60 % · a mode-specific third star such as *never raise the alarm*), credits, XP and records.

---

## ⛰️ Cover works both ways

Hills and buildings block sight for you and for the enemy; other units do not.

- Enemies must **see you** to fire. When you break sight they head for your last known position; aircraft climb to look over the cover and ground units close in. Units alerted by radar keep hunting you, and bosses always know where you are, but both still need a clear shot.
- **Enemy missiles lose their lock** after 0.6 s without sight of you.
- Your target lock needs a clear view too, while your guided missiles climb over obstructions.
- In stealth missions, sensors cannot detect you through cover.

---

## 🎮 Controls built for thumbs

- **Floating flight stick** that re-centres under your thumb, plus a **right-thumb arc**: FIRE, MISSILE, BOOST, BRAKE, FLARES, TARGET, and weapon swaps on the weapon panel.
- **Aim assist** converges guns on the hostile nearest the reticle with velocity lead.
- 🆕 **Customise HUD.** Drag **any** control anywhere and resize it from 60 % to 180 %: radar map, flight stick, every button, even pause. Open it from **Pause → Customise HUD** (over the live battlefield) or **Settings → Customise HUD Layout**. Layouts are saved as screen fractions, so they survive resolution changes.
- 🆕 **Control size.** One setting shrinks or enlarges **all** on-screen controls together (60 %–140 %): **Settings → On-screen control size**, or **Pause → Control size** to step 70 / 85 / 100 / 115 / 130 % and see it instantly behind the menu. It stacks with per-control sizes from the HUD editor.
- Desktop/editor: **WASD / arrows** fly, **Q/E** aim/rudder, **R/F** climb/descend, **Shift** boost, **Ctrl** brake, **Space** guns, **K** / right mouse ordnance, **G** reload, **Tab** target, **1/2** cycle weapons, **X** flares, **Esc** pause, **O** objectives.

### ✈️ Throttle gears

A throttle quadrant on the left of the HUD sets your **cruise speed in 5 gears** (15 · 35 · 55 · 78 · 100 %), like an aircraft throttle. Use **▲ / ▼** or drag the lever on touch, **D-pad ▶ / ◀** on a controller (one gear per press), or **= / −** on a keyboard. Boost and brake still override it while held. The game remembers your last gear, and the lever can be moved and resized in the HUD editor.

### 🤝 Co-op multiplayer (local, no servers)

Fly a mission with a friend: **two drones, one battlefield**.

1. The host taps **CO-OP MULTIPLAYER → HOST A GAME** and reads out the **room code** (e.g. `AAE5-KJ`).
2. Both phones join the **same Wi-Fi**, or the friend connects to the **host phone's mobile hotspot**. That works anywhere, with no internet.
3. The friend taps **JOIN A GAME** and types the code (phone keyboard, on-screen keypad, or a controller).
4. The host picks a mission and taps **LAUNCH**. Each player flies the drone from their own hangar.

How it works without a server: the room code encodes the host phone's address on the shared network plus a session number, so the guest connects directly (UDP). The **host phone is the server**: it runs the mission and all enemy AI, streams 15 Hz snapshots (its drone, every enemy, the guest's hull, the objective), and turns the guest's shots into real rounds. The guest flies locally, mirrors enemies, sees host and enemy fire, and gets the same results screen and rewards. Pausing never freezes the shared battle. If the wingman disconnects the host carries on solo; if the host leaves, the guest returns to the menu.

> Internet play (different networks) would need a relay server and is not part of this offline build.

### 🎮 Gamepad support (Xbox · DualShock · DualSense · Android Bluetooth · PC)

Built on Unity's Input System with four action maps (**Flight · Combat · UI · System**). Gameplay only reads logical actions, never devices. Touch and controller work **at the same time**: pick up a pad mid-mission and the touch controls fade back and show button prompts; touch the screen and they return.

| Input | Action | Input | Action |
|---|---|---|---|
| Left stick | Fly (pitch / bank) | Right stick | Aim (nose) + camera free-look |
| RT / R2 | Guns | LT / L2 | Ordnance (once per press) |
| A / ✕ | Climb | B / ○ | Descend |
| X / □ | Reload | Y / △ | Next ordnance |
| LB / RB · L1 / R1 | Previous / next gun | L3 · R3 | Boost · target lock |
| D-pad ↑ ↓ | Flares · brake | D-pad ← → | Throttle gear down / up |
| Start / Options | Pause | View / Create | Mission objectives |

- **Menus:** D-pad / left stick to move, A / ✕ to confirm, B / ○ to go back, LB / RB to switch drone or operation. A highlight ring and a prompt bar use the connected pad's own button names (Xbox or PlayStation, detected automatically or forced in Settings).
- **Settings → Controller settings:** right-stick aim sensitivity, stick dead zone, vibration on/off, prompt style, live connection status and the full button map.
- **Vibration** on gunfire, launches, hits and destruction (where the pad supports it).
- **Hot-plug:** unplugging pauses the mission and falls back to touch; reconnecting is picked up instantly.

---

## ⚙️ Under the hood

| System | Highlights |
|---|---|
| **Flight** | Arcade-sim banked flight, boost energy, terrain / ceiling / boundary protection, look-ahead chase camera with speed FOV and shake |
| **Weapons** | Finite ammunition with supply crates; pooled projectiles with **swept sphere-casts** (fast rounds never tunnel), homing with target lead, proximity fuzes, splash falloff, piercing, airburst, submunitions, burn and EMP effects, swarm target assignment, top-attack guidance |
| **Enemy AI** | 12 unit types, radar networks that raise alarms, missile launch warnings, 3-phase boss, chain explosions, falling and burning wrecks |
| **Content pipeline** | Every drone, weapon, enemy, battlefield and mission is a ScriptableObject in `Resources/Data`, generated by `Tools/generate_data_assets.sh` and editable in the Inspector |
| **Art** | `MeshBuilder` / `ModelFactory` procedural models with rigs, plus imported models via glTFast, with baked distance LODs and procedural fallbacks |
| **Rendering** | URP with HDR, ACES, bloom and grading; custom `Skyfall/VertexLit`, `Skyfall/Terrain` (4-layer world-projected PBR, biplanar cliffs, anti-tiling) and **`Skyfall/SkyPanoramic`** shaders, GPU-instanced scatter, 4 quality tiers |
| **Mobile-safe HDR** | Phone GPUs run Unity's panoramic sky in fp16 (max 65,504), and the HDRI suns reach 264,000. The overflow turned the whole frame black on device. `Skyfall/SkyPanoramic` samples in full float and clamps radiance, and the camera's NaN guard is on. Verified on an S25 Ultra |
| **Audio** | A recorded main-menu theme. Sound effects, engine loops, battlefield ambience and the combat theme are **synthesised at runtime** |
| **Progression** | XP and levels, credits and tech points, upgrades, paint schemes, achievements, atomic JSON save with corrupt-file quarantine and migration |

---

## 🧪 Verification

Latest results, 29 November 2026.

| Check | Command (`Unity.exe -batchmode -projectPath <path> -executeMethod …`) | Result |
|---|---|---|
| Edit-mode suite | `SkyfallVerificationSuite.RunAllTestsCommandLine` | **885 passed, 0 failed** |
| Play-mode harness | `SkyfallPlayModeHarness.RunCommandLine` | Latest full run **433 passed, 0 failed**, 0 runtime errors. An earlier run that day had one co-op check fail (431 / 1); the cause is not identified. The harness forces many objectives to finish, so it does not measure difficulty |
| Android build | `Skyfall.Editor.SkyfallBuildAutomation.BuildAndroidCommandLine` | 139.3 MB APK, 0 errors, 2 warnings; installed and launched on a Galaxy S25 Ultra |
| Phone performance | 4 minutes of hand play, coast and mountain maps | **60.0 fps average, 47.7 fps 1% low**, no thermal throttling reported. Long sessions and other maps are not measured |

---

## 🚀 Build & install

1. Install **Unity 6000.6.10f1** with **Android Build Support** (+ OpenJDK, Android SDK & NDK).
2. Open the project. **Skyfall → 1. Configure Project** sets scenes, IL2CPP, ARM64, Vulkan + GLES3, ASTC and landscape.
3. **Skyfall → Build → Android APK** writes `Builds/Android/OperationSkyfall.apk`.
4. Install with USB debugging on:
   ```
   adb install -r Builds/Android/OperationSkyfall.apk
   ```
   Or copy the APK to the phone and open it (allow "install unknown apps").

The APK is signed with Unity's debug key: fine for your own devices, not for the Play Store.

---

## 🗂️ Project layout

```
Assets/_Project/
  Art/Shaders/        Skyfall/VertexLit · Terrain · SkyPanoramic · FX · Decal
  Art/Imported/       optimised GLB models (+ URP materials, LODs)
  Resources/Data/     ScriptableObjects: 12 drones, 16 weapons, 12 enemies, 10 battlefields, 24 missions
  Scenes/             Boot · MainMenu · Hangar · MissionSelection · Battlefield · MissionResults
  Scripts/Art/        MeshBuilder · ModelFactory (+ Fighters) · PropLibrary · DroneRigAnimator
  Scripts/Weapons/    WeaponController · Projectile · WeaponEffects (burn, EMP, swarm)
  Scripts/Missions/   MissionManager (12 modes) · FlightGate · ReconZone · ConvoyVehicle
  Scripts/UI/         HUD · HudLayout + HudLayoutEditor · Hangar · Briefing · Settings
  Editor/             asset pipeline · verification suite · play-mode harness · capture tools
docs/media/           README images and GIFs (SkyfallReadmeMedia + SkyfallStoreMedia)
docs/playstore/       Google Play listing kit: icon, feature graphic, screenshots, listing text
PRIVACY_POLICY.md     Privacy policy
Tools/generate_data_assets.sh   regenerates all data assets (keeps GUIDs)
```

---

## 🧭 Honest status

- ✅ Automated tests pass as listed above.
- ✅ Galaxy S25 Ultra: the current build launches and plays; a short performance check held 60 fps.
- 🟡 Not yet judged by hand: difficulty and balance with the new cover rules, stealth missions, long-session heat and battery, most maps' performance.
- 🟡 Not yet tested: two-phone co-op, and physical controllers on the phone (controller tests use virtual pads).
- 🟡 Google Play: not released. The upload bundle predates the 29 November changes.

---

## 🎨 Brand kit

<p align="center"><img src="Branding/Marketing/promotional_banner.png" width="820" alt="Promotional banner"/></p>

The [Branding/](Branding/) folder holds the full brand pack, each asset as an individual file. A selection is included here:
- **Logos:** primary, horizontal, emblem, and mono white / orange / dark.
- **Icons:** the 512 px app icon, Android adaptive layers and a 1024 master; 18 HUD/UI icons (SVG + PNG); button skins.
- **Screens:** splash, loading, main menu, pause and mission-map backgrounds.
- **Marketing:** banner, hero, drone and battlefield showcases, social post, Play feature graphic.

Vectors are generated in code (outlined Rajdhani / Orbitron type, no filters). Screens and marketing are real in-engine renders with vector overlays. The game uses the brand icon and splash, the menu logo, a branded loading screen, the pause overlay, the briefing tactical map and the brand HUD icons.

<table><tr>
<td align="center"><img src="Branding/AppIcons/app_icon_512.png" width="160"/><br/>App icon</td>
<td align="center"><img src="Branding/Marketing/hero_artwork.png" width="300"/><br/>Hero art</td>
<td align="center"><img src="Branding/Marketing/drone_showcase.png" width="300"/><br/>Drone showcase</td>
</tr></table>

## 🛒 Google Play & privacy

- **Store listing kit:** [docs/playstore/PLAYSTORE_LISTING.md](docs/playstore/PLAYSTORE_LISTING.md). It has the title, short and full descriptions, a 512 px icon, a 1024×500 feature graphic, eight 1920×1080 gameplay screenshots, and the answers for content rating and data safety.
- **Privacy policy:** [PRIVACY_POLICY.md](PRIVACY_POLICY.md). No accounts, ads, analytics or tracking, and we receive no game data. Progress is saved on your device (Android backup may copy it, if you have backup on). Local co-op sends game data directly between the two phones.

<p align="center"><img src="docs/playstore/feature_graphic.png" width="640" alt="Play Store feature graphic"/></p>

## 📜 Credits & licences

Third-party assets include Poly Haven (CC0) models, terrain textures and HDRIs; ambientCG (CC0) night skies; OFL fonts; and Sketchfab models under their listed licences. The game has a **Settings → Credits & Licences** screen.

- **Quad Rocket Launcher (XM222)** by [Vaportrash](https://sketchfab.com/vaportrash), [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/), from [Sketchfab](https://sketchfab.com/3d-models/quad-rocket-launcher-xm222-2c999365f67e445599b7737291174e27). Modified for mobile use.
- **To confirm before release:** the source and licence of the SF-12 B1 Spirit model and of the main-menu music.

The other drones, gameplay code, shaders, procedural art, VFX and synthesised audio are original to this project.

<div align="center"><sub>Built with Unity 6 · URP · no ads · no analytics</sub></div>
