# Grave Shift: App Store listing

Paste these into App Store Connect → the app → the 1.0 version (and App Information for name, subtitle, category, privacy URL).
Character counts are checked against Apple's limits.

**Before you paste:** clear every line marked `CONFIRM:` (see the end of this file), then delete the marker.

## App Information

**Name** (29/30; IOS.md creates the app as `Grave Shift`, change it here in App Information before the first submission)
```
Grave Shift: Lantern Survival
```

**Subtitle** (29/30)
```
Outlast the undead until dawn
```

**Primary category:** Games → Action · **Secondary category:** Games → Casual

**Privacy Policy URL:** https://play.mellovibes.io/privacy

**Content rights:** Contains third-party content, with the rights to use it: the Kenney and KayKit 3D models (CC0; CONFIRM: the repo has no licence file for them, only README.md's "all CC0"), the Lilita One font (SIL Open Font License, `unity/Assets/Resources/Fonts/LilitaOne-OFL.txt`) and ads through AdMob. The music and sounds are made in the game's code (`Sfx.cs`, no audio files).

## Version 1.0

**Promotional text** (152/170, can be changed any time without a new build)
```
The graveyard is pitch dark and the dead are rising. Keep your lantern lit, pick a new upgrade every level and hold out until dawn burns the horde away.
```

**Description** (1,967/4,000)
```
The graveyard is pitch dark. Your lantern is everything.

You are the night keeper, and the dead are rising. Your weapons aim and fire on their own: you steer with one thumb, gather oil to keep your lantern burning and choose a new upgrade every time you level up. Hold out for eight minutes until dawn breaks and the sunrise burns the horde away.

YOUR LANTERN
• Light is your range: your weapons only hit what the lantern lights
• Light is your clock: the flame burns down faster as the night goes on. Let it run dry and the dark bites
• Oil turns up out in the dark, and tough undead often drop some
• Every level-up makes the lantern flare
• Undead outside the light show only their glowing eyes

BUILD YOUR LOADOUT
• Six weapons: Soul Blaster, Scattergun, Jack-o'-Guard burning pumpkins, Tombfall gravestones, Holy Grenades and Lantern Aura
• Six passive upgrades, from Grave Boots and Iron Heart to Soul Magnet and Coffin Plate
• Pick one of three upgrades on every level-up and grow a different build each run
• Spend gold between runs in the Crypt Shop on permanent upgrades

BOSSES AND A SECOND LEVEL
• Zombies, skeletons, ghosts, vampires, bone brutes and bone mages, with horde waves through the night
• Three graveyard bosses: the Rotting Giant, Count Noctis and the Orc Warlord
• Beat all three to unlock BLOOD MOON and its own three bosses: the Bone Colossus, the Bog Witch and the Lich King
• Every boss drops a treasure chest

SPOOKTOBER
• All through October: candy drops, a decorated graveyard, the Pumpkin King and hats to buy with candy

MADE FOR PHONES
• One-thumb controls: drag anywhere to move, aiming is automatic
• Plays offline, no account needed
• Fell in the dark? Revive once per run with an optional video or 60 gold, or buy NO ADS once and the revive is free, no video (restore it any time from the title screen)
• Pauses itself when you leave the app
• Share your run from the results screen

Can you keep your lantern lit until dawn?
```

**Keywords** (99/100, comma-separated, no spaces; no word from the name or subtitle, which are indexed anyway)
```
zombie,skeleton,roguelike,horde,shooter,halloween,vampire,ghost,boss,arcade,offline,spooky,cemetery
```

**Support URL:** https://play.mellovibes.io (any page where players can reach you works)

**Marketing URL** (optional): https://graveshift.vercel.app

**Copyright:** `2026 Mello Vibes Games`

**What's New in This Version** (first release, Apple shows this from 1.0.1 on):
```
Welcome to Grave Shift! Keep your lantern lit and survive the night shift until dawn.
```

## Screenshot captions (for the framed store images)
1. Keep your lantern lit (highlight: LANTERN)
2. Survive the undead horde (highlight: UNDEAD)
3. Grab oil to push back the dark (highlight: OIL; the teal lantern by the keeper is the oil pickup)
4. Last until dawn (highlight: DAWN)

The four captures in `store/screenshots/` are the Google Play images, which already have a caption and a phone frame
baked in, so the gameplay screen (x 130–949, y 420–1877) is cropped out first, 2 px inside the bezel. Rebuild them with:
```bash
mkdir -p /tmp/gs-crop
for i in 1 2 3 4; do sips -c 1454 816 --cropOffset 422 132 store/screenshots/$i.png --out /tmp/gs-crop/$i.png; done
F=unity/Assets/Resources/Fonts/LilitaOne.ttf
swift tools/store_shots.swift $F 1206 2622 store/app-store/iphone-6.3/01-lantern.png /tmp/gs-crop/1.png "Keep your lantern lit" "lantern"
swift tools/store_shots.swift $F 1320 2868 store/app-store/iphone-6.9/01-lantern.png /tmp/gs-crop/1.png "Keep your lantern lit" "lantern"
# ...and the same for 02-undead-horde (2.png), 03-oil (3.png) and 04-until-dawn (4.png) with the captions above
```
A fifth image (a LEVEL UP! card or a boss fight) needs a new capture: there isn't one in the repo yet.

## App Review information
**Notes for the reviewer** (3,423/3,500 characters; also the reply if App Review sends a Guideline 2.1 information request):
```
Hello, and thank you for reviewing Grave Shift: Lantern Survival.

1. Purpose and target audience
Grave Shift is a casual, single-player arcade survival game for teens and adults who like short action sessions. The player is a night keeper in a dark cartoon graveyard: move with one thumb while the weapons aim and fire on their own, collect oil to keep the lantern lit, pick an upgrade on each level-up and survive 8 minutes until dawn. Gold earned in a run buys permanent upgrades. Beating the three graveyard bosses unlocks a second level, Blood Moon. It plays offline and keeps progress on the device.

2. How to access the main features
No account, login or sample data is needed. Launch the app and tap PLAY on the title screen. Drag anywhere to move; aiming is automatic. The II button (top right during play) pauses the game with RESUME and QUIT RUN.
- Remove Ads (non-consumable, product ID graveshift.remove_ads): the NO ADS button (with its local price) in the row at the bottom of the title screen. It appears as soon as the App Store returns the product.
- Restore Purchases: the RESTORE button in the same row on the title screen, shown until Remove Ads is owned.
- Privacy policy: the PRIVACY POLICY button in the same row on the title screen. It opens https://play.mellovibes.io/privacy in Safari.
- AD CHOICES: in the same row, only where Google's consent rules apply, to change ad consent.
- Rewarded video (optional, the only ad in the game): when the keeper falls, the results screen offers REVIVE (WATCH AD) once per run. With Remove Ads it reads REVIVE (FREE) and no video plays; with no video ready it offers REVIVE (60 GOLD) instead. No ad ever plays unless the player taps that button.
- SHOP (title screen): permanent upgrades bought with in-game gold. SOUND ON/OFF is next to it.
- SHARE (results screen): the iOS share sheet with the run's result.
There is no daily reward and the app sends no notifications.

3. External services
- Google AdMob (Google Mobile Ads SDK), with Google's User Messaging Platform consent form: the optional rewarded video.
- Apple In-App Purchase (StoreKit) through Unity IAP: buying and restoring Remove Ads.
- Apple App Tracking Transparency: the tracking prompt is shown once at first launch, after Google's consent form where it applies. Every feature works if the player says no.
The game has no servers, accounts, login, AI services, push notifications or analytics of its own.

4. Regional differences
The app is the same in every region. Google's consent form and the AD CHOICES button appear only where required (such as the EEA, the UK and Switzerland), the Remove Ads price is shown in the local currency set by Apple, and how often a rewarded video is available depends on Google's ad inventory in that country. Every October the game runs a seasonal Spooktober event (candy, a pumpkin boss and hats), set by the device's date and the same everywhere.

5. Regulated industry and third-party material
The app is a game and is not in a regulated industry. Its third-party material is licensed for this use: CONFIRM: the 3D models are from Kenney (kenney.nl: Graveyard Kit, Mini Characters, Mini Dungeon, Blaster Kit) and KayKit (Skeletons, Halloween Bits), released under the CC0 public-domain license. The Lilita One font is under the SIL Open Font License. All music and sound effects are synthesized by the game's own code.

Thank you,
Mello Vibes Games
```
**Sign-in required:** No

Where the UI code puts things (`UI.cs`): NO ADS, RESTORE, PRIVACY POLICY and AD CHOICES are one row at the bottom of the
title screen (`ShowMenu`), on the phone builds only. RESTORE shows on iPhone until Remove Ads is owned; NO ADS shows once
the product has loaded. The pause menu (`ShowPause`) has only RESUME and QUIT RUN: there is no NO ADS, RESTORE or
privacy button in it, and no Settings screen. The only rewarded video is the revive on the results screen (`Game.Revive`).

## Age rating answers (expect 13+, the tier that replaced 12+)
Cartoon or fantasy violence: **Frequent or Intense** · Realistic violence: None · Horror or fear themes: **Infrequent or Mild** · Sexual content or nudity: None · Profanity or crude humor: None · Alcohol, tobacco or drugs: None · Mature or suggestive themes: None · Simulated gambling: None · Contests: None · Guns or other weapons (if asked): Frequent · Unrestricted web access: No · Medical or treatment information: No · User-generated content / messaging: No · In-app purchases: Yes · Advertising: Yes (rewarded, player-initiated)

- **Cartoon or fantasy violence, Frequent:** every run is eight minutes of auto-firing blasters, grenades and falling tombstones at toy-like zombies, skeletons, ghosts and vampires, who vanish in a puff with no blood or gore.
- **Horror or fear themes, Mild:** a dark graveyard with undead and glowing eyes in the dark sets the mood all run, but it is low-poly cartoon art with no jump scares, gore or disturbing imagery.
- **Guns or other weapons:** the keeper's weapons are cartoon sci-fi blasters and "Holy Grenades" (Kenney Blaster Kit).
- Treasure chests are not loot boxes: they drop from bosses and always give two level-ups and 15 gold, never for money.

## App Privacy answers
Data collection: **Yes**. Every row comes from Google's privacy manifests in the build: the Google Mobile Ads SDK
(`GoogleMobileAdsResources.bundle`) declares all seven data types with their advertising and analytics purposes, and
Google's UMP consent SDK (`UserMessagingPlatformResources.bundle`) adds App functionality to Coarse location, Product
interaction and Performance data. Unity IAP
(`com.unity.purchasing`) and Unity Services Core declare no collected data, and Grave Shift has no RevenueCat (no package,
no `csc.rsp`), so ORBIT DEPOT's Purchase history row is gone. Checked against `unity/Packages/manifest.json`
(`com.google.ads.mobile` 11.6.0 → Google-Mobile-Ads-SDK ~> 13.11 and GoogleUserMessagingPlatform 3.1.0,
`com.unity.purchasing` 5.4.4) and the manifests inside `~/games/archives/graveshift.xcarchive`. Check them again when an SDK is updated.

| Data type | Used for | Linked to user | Used for tracking |
|---|---|---|---|
| Identifiers → Device ID | Third-party advertising, Developer's advertising, Analytics | Yes | Yes |
| Location → Coarse location | Third-party advertising, Developer's advertising, Analytics, App functionality | Yes | No |
| Usage data → Advertising data | Third-party advertising, Developer's advertising, Analytics | Yes | No |
| Usage data → Product interaction | Third-party advertising, Developer's advertising, Analytics, App functionality | Yes | No |
| Diagnostics → Crash data | Analytics | No | No |
| Diagnostics → Performance data | Third-party advertising, Developer's advertising, Analytics, App functionality | No | No |
| Diagnostics → Other diagnostic data | Third-party advertising, Developer's advertising, Analytics | No | No |

## In-app purchase to attach to the version
`graveshift.remove_ads` (unique across the Apple account; Google Play keeps `remove_ads`), non-consumable, $2.99, display name "Remove Ads", description "Get every reward instantly, no videos." It matches `IosRemoveAdsProduct` in `unity/Assets/Scripts/Ads.cs` and the product ID in `IOS.md`. Add it under the version's **In-App Purchases** section before submitting, with its review screenshot (the title screen's NO ADS button; capture one from TestFlight, the repo has none).

**Review note for the purchase:**
```
Remove Ads is a one-time pass: the revive on the results screen becomes REVIVE (FREE) and no video ever plays. Buy it with NO ADS on the title screen; RESTORE is next to it.
```

## Required images
| Asset | Size | Count |
|---|---|---|
| iPhone with Dynamic Island (medium, 6.1"/6.3") screenshots | 1206 × 2622 | `store/app-store/iphone-6.3/` (4): the slot App Store Connect asks for |
| 6.9" iPhone screenshots (if a 6.9" slot is shown) | 1320 × 2868 | `store/app-store/iphone-6.9/` (4) |
| 13" iPad screenshots | 2064 × 2752 | not needed: version 1.0 is iPhone-only (iPads run it in iPhone mode) |
| App preview video, iPhone | 886 × 1920, 15–30 s | optional, not made yet |
| Product page header | 3840 × 1646 | optional, not made yet |
| App icon | 1024 × 1024 | comes from the build |

## CONFIRM before submitting
- **3D model licences:** the repo has no LICENSE file for the Kenney or KayKit models (only README.md's "all CC0" and the pack names). Check each pack's licence (Kenney Graveyard Kit, Mini Characters, Mini Dungeon, Blaster Kit; KayKit Skeletons, Halloween Bits) before telling Apple they are CC0, ideally by adding their `License.txt` files to `unity/Assets/Resources/Kenney/`.
