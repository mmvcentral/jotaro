# Jotaro Kujo - MUGEN Character

A MUGEN fighting game character based on **Jotaro Kujo** from *JoJo's Bizarre Adventure: Stardust Crusaders*.

## Character Introduction

### Character Name
**Jotaro Kujo** (空条 承太郎, Kūjō Jōtarō)

### Original Creator
**Warusaki3** (割裂3)

### Source Material
- **Series:** JoJo's Bizarre Adventure (ジョジョの奇妙な冒険)
- **Part:** Stardust Crusaders (スターダストクルセイダース)
- **Original Author:** Hirohiko Araki (荒木飛呂彦)
- **Publisher:** Shueisha

### Character Storyline
Jotaro Kujo is the main protagonist of Part 3 of JoJo's Bizarre Adventure. He is a 17-year-old high school student who discovers he possesses a Stand—a supernatural manifestation of fighting spirit. His Stand, **Star Platinum**, is one of the most powerful in the series, capable of incredible speed and precision. Jotaro travels to Egypt with his grandfather Joseph Joestar and allies to defeat DIO, a vampire who has awakened after 100 years. Jotaro is known for his cool demeanor, catchphrase "Yare yare daze" (やれやれだぜ), and Star Platinum's battle cry "Ora ora ora!"

---

## System Architecture

### Fight Mode Overview

The character operates in a **dual-mode system**:

1. **Main Body Mode (本体モード)** – Jotaro fights alone with standard attacks
2. **Stand Mode (スタンドモード)** – Star Platinum appears and fights; uses Stand Gauge

### File Structure

| File | Purpose |
|------|---------|
| `jotaro.def` | Character definition, palette references, file includes |
| `jotaro.cns` | Main state controller, variables, movement, attacks |
| `jotaro_system.cns` | Stand gauge, message icons, time stop, combo system |
| `jotaro_damage.cns` | Hit reactions (HITG_SHAKE, HITC_SHAKE, HITA_SHAKE, etc.) |
| `jotaro.cmd` | Input commands, special move inputs |
| `jotaro.air` | Animation definitions and collision boxes |
| `config.txt` | Display configuration (Stand gauge, WINNER, to be continued) |

### State Architecture

- **Statedef 0:** Stand (idle)
- **Statedef 10–12:** Crouch transitions
- **Statedef 20:** Walking
- **Statedef 40, 50:** Jump start and air
- **Statedef 100, 105:** Run forward/backward
- **Statedef 200–430:** Ground attacks (forward kick, mid, low, crouch)
- **Statedef 300–530:** Stand mode attacks
- **Statedef 600–720:** Air attacks
- **Statedef 800–900:** Recovery, throw
- **Statedef 1000–1180:** Ora Ora, Star Platinum, Back Drop, Star Finger
- **Statedef 3000–3350:** Yare Yare Daze (time stop), Ora Ora Ora
- **Statedef 5000–5110:** Hit states (shake, slide, fall, bounce)
- **Helper 10000:** Star Platinum (Stand)
- **Helper 20000:** Additional Stand-related helper

### Variable System (Key Variables)

- **Var(8):** 1 = Stand mode, 2 = Time stop mode
- **Var(49):** Stand mode flag (0 = main body, 1 = Stand)
- **Var(37–39):** Time stop management
- **Var(54):** Stand gauge value
- **Var(41):** Turn/target specification

---

## Skills & Special Moves

### Main Body Mode Skills

| Input | Skill Name | Description |
|-------|------------|-------------|
| 6+X/Y/Z | Ora Ora 1/2/3 | Star Platinum's rapid punch (light/mid/heavy) |
| 4+2+1+X/Y/Z | Back Drop | Grapple/throw attack |
| 6+2+3+X/Y/Z | Star Finger | Extended finger thrust (when available) |
| 2+1+4+X/Y/Z | Star Platinum 1/2/3 | Stand summon attacks |
| 236+S | Stand Thrust Out | Summon Stand from Stand mode |
| 236+XX/YY/ZZ | Ora Ora Ora | Extended rapid punch (requires power) |
| 214+XX/YY/ZZ | Star Platinum (double) | Strong Stand attack |
| 2×360+XX/YY/ZZ | Yare Yare Daze | **Time Stop** (requires 2 gauges) |
| 6+Y+X+6S | Star Finger - The World | Time stop + Star Finger (3 gauges) |
| 4+2+1+A | Star Finger (special) | Time stop gauge activation |

### Stand Mode Skills

- Same special moves with Stand combo system
- **Stand Combo:** Chain X/Y/Z into combo strings
- **Combo Cancel:** Cancel into specials during combo
- Stand gauge depletes when hit; at 0 = Stand Crash

### Emergency & Movement

- **Recovery:** X+Y, Y+Z, Z+X, or X+Y+Z (air recovery)
- **Double Jump:** Hold Up in Stand mode (2段ジャンプ)
- **Kick Evade:** Not available in Stand mode

---

## Animations & Counter Parties

### Animation Structure

- **Anim 0–15:** Stand idle, turn
- **Anim 20–21:** Walk forward/back
- **Anim 40–43:** Jump start (neutral, forward, back)
- **Anim 100–105:** Run
- **Anim 200–430:** Ground attacks
- **Anim 300–530:** Stand mode attacks
- **Anim 5000–5110:** Hit reactions (ground, crouch, air)
- **Anim 20000+:** Stand (Star Platinum) animations

### Hit Reaction Chain

1. **HITG_SHAKE (15000)** → Ground hit shake
2. **HITG_SLIDE (15001)** → Ground slide back
3. **HITC_SHAKE (15010)** → Crouch hit
4. **HITC_SLIDE (15011)** → Crouch slide
5. **HITA_SHAKE (15020)** → Air hit
6. **HITA_UP (15030)** → Launched upward
7. **HITA_RECOV (15040)** → Air recovery
8. **HITA_FALL (15050)** → Falling
9. **HIT_BOUNCE (15100)** → Ground bounce/land

### Counter Party Interactions

- **Target Display:** Opponent targeting for time stop
- **11-Player Mode:** Special target display behavior
- **Stand vs Stand:** Compatible with other Warusaki3 JoJo characters (e.g., DIO)
- **fvar(39):** Game system identifier for palette/display sync

---

## Documentation Index

| Document | Description |
|----------|-------------|
| [docs/TRANSLATION.md](docs/TRANSLATION.md) | Japanese-to-English translation reference for all files |
| [docs/log.md](docs/log.md) | Development history, update log, creator credits |

---

## Technical Specifications

- **MUGEN Version:** 06, 14, 2003
- **Character Version:** January 26, 2011
- **Resolution:** 320×240 (scaled from 384×224)
- **Palettes:** 12 (Standard, Anime, age variants, Easy JoJo)
- **Buttons:** 4-button (High, Mid, Low, Stand)

---

## License

This character is an **edition from the original author** (Warusaki3) and is released under the **Creative Circle** license.

**Creative Circle License (同人サークルライセンス):**

This MUGEN character is a fan-made derivative work based on *JoJo's Bizarre Adventure* by Hirohiko Araki. The original series and characters are © Hirohiko Araki / Shueisha.

- This work is provided for **non-commercial fan use** only.
- Redistribution for **profit** is prohibited without permission from the original creator (Warusaki3).
- Please respect the original manga/anime and the MUGEN character author.
- Modifications and derivative works should credit the original creator.

*JoJo's Bizarre Adventure* (ジョジョの奇妙な冒険) is a registered trademark of Hirohiko Araki and Shueisha. This character is not officially affiliated with or endorsed by the copyright holders.
