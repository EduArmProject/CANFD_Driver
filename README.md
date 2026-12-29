# EduArm – Daisy-Chained CAN-FD Stepper Motor Driver

Carte driver pour moteur pas à pas **NEMA 17**, pilotée en **CAN-FD** et **chaînable** (daisy-chain). Elle se fixe directement au dos du moteur et embarque un **encodeur magnétique 14 bits** pour connaître la position de l'arbre.

![Rendu 3D](./docs/img/render_3D.png)

Conçue pour le projet **EduArm** (bras robotique éducatif).

![KiCad](https://img.shields.io/badge/KiCad-10.0-314cb0)
![Couches](https://img.shields.io/badge/PCB-4%20couches-blue)
![Format](https://img.shields.io/badge/format-42%2C3%20×%2042%2C3%20mm-lightgrey)

| | |
|---|---|
| **Auteur** | Corentin_k_ |
| **Date** | 29/12/2026 |
| **Version** | V2  |
| **Outil** | KiCad 10.0.8 |



---

## Sommaire

1. [Structure du dépôt](#structure-du-dépôt)
2. [Fonctionnalités](#fonctionnalités)
3. [Aperçu](#aperçu)
4. [Architecture](#architecture)
5. [Caractéristiques](#caractéristiques)
6. [Composants principaux](#composants-principaux)
7. [Protections d'entrée](#protections-dentrée)
8. [Connecteurs et interface](#connecteurs-et-interface)
9. [Brochage du microcontrôleur](#brochage-du-microcontrôleur)

---
## Structure du dépôt

```
.
├── README.md
├── CANFD_DRIVER.kicad_pro
├── CANFD_DRIVER.kicad_sch
├── CANFD_DRIVER.kicad_pcb
├── lib/                  # symboles et empreintes et modèle 3D
├── fp-lib-table          # bibliothèques d'empreintes du projet
├── sym-lib-table         # bibliothèques de symboles du projet
├── production/           # Gerbers, BOM et positions pour fabrication
└── docs/
    ├── CANFD_DRIVER_sch.pdf
    ├── CANFD_DRIVER_pcb.pdf
    └── img/
```

---

## Fonctionnalités

- Pilotage d'un moteur pas à pas NEMA 17 par un **TMC2209** : microstepping jusqu'à 1/256, courant réglable par UART, modes **StealthChop2** (silencieux) et **SpreadCycle**.
- **Détection de blocage sans capteur** (StallGuard4) : la broche `DIAG` passe à l'état haut au calage du moteur.
- Bus **CAN-FD** (jusqu'à 5 Mbit/s) avec **deux connecteurs XT30** qui transportent l'alimentation 24 V et le bus : les cartes se chaînent les unes aux autres.
- **Adresse CAN** réglable par un commutateur DIP (8 adresses) et **terminaison 120 Ω** activable.
- **Encodeur magnétique AS5047P** (14 bits, SPI) placé dans l'axe du moteur.
- Alimentation 24 V protégée (fusible + TVS), régulateur **3,3 V** intégré.
- Programmation et débogage par **SWD** (ST-Link), boutons `BOOT` et `RST`, 3 LED d'état.

## Aperçu

### Schématique

![Schématique](./docs/img/schematic.png)

[Schématique complète (PDF)](./docs/CANFD_DRIVER_SCH.pdf)

### PCB

![PCB](./docs/img/pcb_routes.png)

[(PDF)](docs/CANFD_DRIVER_PCB.pdf)

### Rendu 3D

![Rendu 3D](./docs/img/render_3D.png)

---

## Architecture

```mermaid
flowchart TB
    PWR["Alimentation 24 V<br/>XT30 x2 (chaînage)"] --> FUSE["Fusible 3 A + TVS 26 V"]
    FUSE --> TMC["TMC2209<br/>driver pas à pas"]
    FUSE --> BUCK["Buck 3,3 V<br/>LMR50410"]
    BUCK -->|"3,3 V"| MCU["STM32G431CBT6"]
    MCU -->|"STEP / DIR / EN / UART"| TMC
    TMC -->|"DIAG"| MCU
    TMC -->|"2 phases"| MOT["Moteur NEMA 17"]
    MCU <-->|"SPI"| ENC["AS5047P<br/>encodeur 14 bits"]
    MCU <-->|"FDCAN1"| CANT["TCAN3413<br/>+ TVS PSM712"]
    CANT <--> BUS["Bus CAN-FD<br/>XT30 x2 (chaînage)"]
    SWD["Connecteur SWD<br/>ST-Link"] <--> MCU
```

---

## Caractéristiques

| Paramètre | Valeur |
|---|---|
| Tension d'alimentation | **24 V DC** nominal (limite du TMC2209 : 4,75 à 29 V) |
| Courant moteur | Réglable par UART. Limite matérielle : sense 2 × 0,11 Ω 0,5 W, soit 1,77 A RMS programmable au maximum, mais **1,4 A RMS en continu recommandé** (limite thermique du TMC2209) : régler `IRUN` ≤ 24 et réduire `IHOLD` à l'arrêt |
| Microstepping | Jusqu'à 1/256 |
| Bus de communication | CAN-FD, 5 Mbit/s maximum |
| Adresses CAN | 8 (DIP 3 bits) |
| Capteur de position | AS5047P, 14 bits (16 384 positions par tour) |
| Microcontrôleur | STM32G431CBT6 (Cortex-M4F, 128 Ko Flash, LQFP48) |
| Horloge | Quartz 16 MHz (HSE) |
| PCB | 4 couches, 1,6 mm, **42,3 × 42,3 mm**, entraxe de fixation **31 mm** (NEMA 17) |
| Règles de conception | Piste / espace min. 0,25 / 0,20 mm, perçage min. 0,3 mm |

---

## Composants principaux

> Prix indicatifs relevés sur LCSC (novembre 2026), susceptibles de varier.

### Microcontrôleur

**STM32G431CBT6** – Cortex-M4F avec FDCAN, LQFP48.
[LCSC C529355](https://www.lcsc.com/product-detail/C529355.html) – 4,43 € l'unité

**Quartz X322516MLB4SI** – 16 MHz, 9 pF, boîtier 3225, pour l'horloge HSE.
[LCSC C13738](https://www.lcsc.com/product-detail/C13738.html) – 0,45 € les 5

### Driver de moteur pas à pas

**TMC2209-LA-T** (Trinamic / Analog Devices)
[LCSC C2150710](https://www.lcsc.com/product-detail/C2150710.html) – 2,57 € l'unité

| | |
|---|---|
| Tension moteur | 4,75 à 29 V |
| Courant de sortie | jusqu'à 2 A RMS |
| Interfaces | STEP / DIR et UART (adresse 0) |
| Microstepping | 1/8 à 1/64 par broches, jusqu'à 1/256 par UART |
| Modes | StealthChop2 (silencieux), SpreadCycle (couple élevé), StallGuard4 (détection de blocage) |
| Mise en veille | Broche `EN` tirée à 3,3 V par une résistance : **moteur désactivé au démarrage** |

### Alimentation 3,3 V

**LMR50410Y3FQDBVRQ1** – régulateur buck synchrone 3,3 V fixe, 2,1 MHz.
[LCSC C5219374](https://www.lcsc.com/product-detail/C5219374.html) – 1,46 € l'unité

| | |
|---|---|
| Entrée | 4 à 36 V |
| Sortie | 3,3 V, 1 A (alimente MCU, CAN, encodeur) |

Le cavalier `JP2` relie la sortie du buck (`BUCK_3V3`) au rail `+3V3` : c'est un **jumper d'isolation**, pas un sélecteur d'alimentation. Fermé = fonctionnement normal. Ouvert = buck isolé, pour tester la partie MCU/actionneur séparément, par exemple alimentée par le ST-Link.

> ⚠️ **Ne jamais fermer JP2 si le ST-Link alimente la carte avec le 24 V présent** : la broche 1 du connecteur SWD est reliée directement au `+3V3`, deux sources 3,3 V se retrouveraient en parallèle (backfeed).

### Encodeur magnétique

**AS5047P-ATSM** – capteur de position angulaire 14 bits, sortie SPI.
[LCSC C962063](https://www.lcsc.com/product-detail/C962063.html) – 4,81 € l'unité

| | |
|---|---|
| Résolution | 14 bits |
| Alimentation | 3,3 V, environ 15 mA |
| Interface | SPI (mode 1) |

### Transceiver CAN-FD

**TCAN3413DR** – transceiver CAN-FD 3,3 V.
[LCSC C22433320](https://www.lcsc.com/product-detail/C22433320.html) – 1 € l'unité

| | |
|---|---|
| Débit | jusqu'à 5 Mbit/s |
| Courant d'alimentation | environ 42 mA |
| Entrées logiques | TXD / RXD à 3,3 V (FDCAN1 du STM32) |
| Sorties bus | CANH / CANL |

**PSM712-LF-T7** (ProTek, réseau TVS double) – protection ESD des lignes CANH / CANL, choisie parce qu'elle est en **basic chez JLCPCB**.
[LCSC C32677](https://www.lcsc.com/product-detail/C32677.html)

Protection asymétrique −7 V / +12 V, capacité 75 pF/ligne à 0 V (45 pF à VRWM) : elle charge le bus, donc **ne pas remonter les condensateurs 22 pF** (C13/C14, supprimés en V2) et valider l'œil CAN à 5 Mbit/s avec le nombre réel de cartes.

### Interface utilisateur

| Fonction | Référence | LCSC | Prix |
|---|---|---|---|
| DIP 4 positions | 3 bits d'adresse CAN + 1 terminaison | [C54769760](https://www.lcsc.com/product-detail/C54769760.html) | 0,54 € l'unité |
| LED rouge | Présence du 3,3 V | [C84256](https://www.lcsc.com/product-detail/C84256.html) | basic JLC |
| LED verte | Initialisation réussie | [C2297](https://www.lcsc.com/product-detail/C2297.html) | basic JLC |
| LED bleue | Transmission CAN en cours | [C2293](https://www.lcsc.com/product-detail/C2293.html) | basic JLC à confirmer au devis |
| Boutons | `BOOT` et `RST`, B3U-1000P | [C231329](https://www.lcsc.com/product-detail/C231329.html) | extended JLC |

---

## Protections d'entrée

L'alimentation 24 V traverse deux protections avant d'atteindre le driver et le régulateur.

| Composant | Référence | Rôle |
|---|---|---|
| **Fusible F1** | SART S1206-SD-3.0A, 3 A temporisé, 63 V DC, pouvoir de coupure 50 A. [LCSC C553935](https://www.lcsc.com/product-detail/C553935.html) | Coupe le circuit en cas de court-circuit ou de surintensité prolongée (driver en défaut, par exemple).   |
| **TVS1** | SMAJ26A, tension de service 26 V. [LCSC C260403](https://www.lcsc.com/product-detail/C260403.html) | Absorbe les surtensions transitoires (pics de régénération du moteur, commutations). Protège le TMC2209 (maximum absolu 32 V) et le buck. |

> **Pas de protection contre l'inversion de polarité** : les connecteurs XT30 sont détrompés. Bien faire attention au cablage avant le premier branchement !

---

## Connecteurs et interface

### Alimentation et bus CAN (J1, J2)

Deux connecteurs **XT30PW (2+2)** montés en parallèle pour le chaînage. Chacun transporte l'alimentation 24 V (broches P et N) et le bus CAN (broches de signal S1 et S2).
[C19268030](https://www.lcsc.com/product-detail/C19268030.html) + [C19268028](https://www.lcsc.com/product-detail/C19268028.html) – 0,57 € + 0,35 € l'unité

| Broche | Signal |
|---|---|
| P | +24 V |
| N | GND |
| S1 | CAN_H |
| S2 | CAN_L |

### Sortie moteur (J5)

Connecteur JST PH 4 broches S4B-PH-K-S. [LCSC C157926](https://www.lcsc.com/product-detail/C157926.html)

| Broche | Signal | Bobine |
|:---:|---|---|
| 1 | OA1 | A |
| 2 | OA2 | A |
| 3 | OB1 | B |
| 4 | OB2 | B |

### Programmation (SWD, J3)

Connecteur 1×6 au pas de 2,54 mm. [LCSC C492405](https://www.lcsc.com/product-detail/C492405.html)

| Broche | Signal |
|:---:|---|
| 1 | +3V3 |
| 2 | SWCLK |
| 3 | GND |
| 4 | SWDIO |
| 5 | SWNRST |
| 6 | SWO |

### Commutateur DIP

| Interrupteur | Fonction |
|:---:|---|
| 1 à 3 | Adresse CAN (0 à 7) |
| 4 | Terminaison CAN 120 Ω (à fermer sur la dernière carte du bus) |

---

## Brochage du microcontrôleur

| Broche | Signal | Fonction |
|:---:|---|---|
| PA8 | `MOTOR_EN` | Activation du driver (actif à l'état bas) |
| PA9 | `MOTOR_STEP` | Impulsions de pas (TIM1) |
| PB15 | `MOTOR_DIR` | Sens de rotation |
| PB10 | `MOTOR_UART` | UART du TMC2209 (USART3, mode half-duplex) |
| PB14 | `MOTOR_DIAG` | Sortie StallGuard / erreur du driver |
| PA5 / PA6 / PA7 | `SPI_CLK` / `SPI_MISO` / `SPI_MOSI` | SPI1 vers l'encodeur |
| PA1 | `SPI_CS` | Chip select de l'encodeur |
| PA11 / PA12 | `CAN_RX` / `CAN_TX` | FDCAN1 |
| PB4 / PA15 / PB12 | `DIP1` / `DIP2` / `DIP3` | Adresse CAN |
| PB11 | `LED_BLUE` | Transmission CAN |
| PB13 | `LED_GREEN` | Initialisation |
| PA13 / PA14 | `SWDIO` / `SWCLK` | Débogage |
| PB8 | `BOOT0` | Bouton `BOOT` |
| PG10 | `NRST` | Bouton `RST` |

---

## Fabrication (JLCPCB / LCSC)

- Chaque composant porte son champ **LCSC** dans le schéma **et** sur l'empreinte du PCB : JLC lit la BOM depuis le PCB, régénérer la BOM depuis le PCB après toute modification.
- Passifs et LED en **basic** autant que possible (100 nF C14663, 4,7 µF C19666, 1 kΩ C21190, 120 Ω C22787, PSM712 C32677…) pour limiter les frais extended.
- Avant commande : refill des zones, ERC et DRC propres, puis régénérer Gerbers, BOM et positions dans `production/` dans le même commit que le schéma et le PCB.
- Vérifier les stocks au devis, en particulier les 10 µF 0805 C440198 et le buck C5219374.
- Terminaison CAN : fermée uniquement aux deux extrémités physiques du bus, environ 60 Ω mesurés entre CAN_H et CAN_L bus éteint.

## Changements V2 (29/12/2026)

- Uniformisation des passifs, points de test TP1-TP4, freins thermiques sur les plans de masse.
- Protection CAN : PSM712-LF-T7 basic, condensateurs 22 pF C13/C14 supprimés.
- JP2 : jumper d'isolation du rail 3,3 V (voir règle ST-Link ci-dessus), SWD 1×6 avec SWO.
- Pistes de puissance élargies (+24V_PROT 0,8 mm, +3V3 0,4 mm, sorties moteur évasées depuis les pads du TMC), netclasses Motor et CAN_FD assignées.
- Références LCSC complétées sur les 50 composants, schéma et PCB synchronisés.

---

*Corentin K. – Projet EduArm – 2026*
