# Gestion Automatisée et Supervision d'une Citerne (ESP32)

Projet réalisé dans le cadre du **BTS CIEL – Option B** : surveillance automatisée des niveaux d'eau d'une citerne, pilotage de deux pompes de vidange, signalisation d'alarme locale (LCD I²C, voyant rouge, sirène) et interface Web consultative hébergée par l'ESP32.

## Lien vers la simulation Mokxi
* **Projet interactif :** https://app.mokxi.com/p/wu903ZYUOd8c37sP

## Problème traité et fonctionnement attendu
Le système surveille trois seuils de niveau (`N1`, `N2`, `N3`) afin de commander la vidange et d'éviter tout débordement de la citerne :
* **Niveau 0 – bas (`0, 0, 0`) :** Pompes P1 et P2 à l'arrêt, voyant et sirène éteints.
* **Niveau 1 (`1, 0, 0`) :** Pompe P1 en marche, Pompe P2 à l'arrêt, alarme éteinte.
* **Niveau 2 (`1, 1, 0`) :** Pompes P1 et P2 en marche, alarme éteinte.
* **Niveau 3 – critique (`1, 1, 1`) :** Pompes P1 et P2 en marche, voyant rouge (V1) et sirène (BZ1) activés.
* **Défaut capteur (ex. `0, 1, 0`) :** Affichage `ERREUR NIVEAU` sur le LCD et passage en **état sûr** (P1 + P2 + alarmes activés pour prévenir tout débordement).

## Composants utilisés et brochage (ESP32 DevKit V1)
* **Entrées (`INPUT_PULLUP`, actif à `LOW` vers `GND`) :**
  * `N1` : GPIO `D4`
  * `N2` : GPIO `D27`
  * `N3` : GPIO `D14`
* **Sorties (actif à `HIGH` = 3,3 V) :**
  * `P1` : GPIO `D25` (LED verte 1 + module relais 5 V + mini-pompe 1)
  * `P2` : GPIO `D18` (LED verte 2 + module relais 5 V + mini-pompe 2)
  * `V1` : GPIO `D19` (LED rouge d'alarme critique)
  * `BZ1` : GPIO `D5` (Buzzer / sirène)
* **Affichage local :** Écran LCD 16 × 2 I²C (adresse `0x27`, `SDA` sur `D21`, `SCL` sur `D22`).

## Consignes pour lancer le projet
1. Ouvrir le lien de simulation Mokxi ci-dessus (ou flasher le programme C++ ci-dessous sur une carte ESP32 DevKit V1 avec les bibliothèques `LiquidCrystal_I2C` et `WebServer`).
2. Démarrer la simulation
