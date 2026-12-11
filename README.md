# 💧 Gestion Automatisée et Supervision d'une Citerne (ESP32)

![Formation](https://img.shields.io/badge/Formation-BTS%20CIEL%20Option%20B-1B365D?style=for-the-badge)
![Plateforme](https://img.shields.io/badge/Microcontr%C3%B4leur-ESP32%20DevKit%20V1-007791?style=for-the-badge)
![Simulateur](https://img.shields.io/badge/Simulation-Mokxi-2E7D32?style=for-the-badge)
![Statut](https://img.shields.io/badge/Validation-8%2F8%20Essais%20Conformes-success?style=for-the-badge)

Projet de surveillance et de vidange automatisée d'une citerne de stockage d'eau. Le système prévient tout risque de débordement en pilotant deux pompes de vidange, une signalisation d'alarme locale (LCD I²C, voyant rouge, sirène) et une interface Web consultative hébergée par l'ESP32.

🔗 **Accéder à la simulation interactive Mokxi :** [https://app.mokxi.com/p/wu903ZYUOd8c37sP](https://app.mokxi.com/p/wu903ZYUOd8c37sP)

---

## 1. 📐 Chaîne d'Information et Chaîne d'Énergie

```mermaid
flowchart LR
    subgraph CI ["🔵 CHAÎNE D'INFORMATION"]
        direction LR
        A["<b>ACQUÉRIR</b><br/>3 Détecteurs de niveau<br/>N1 (D4), N2 (D27), N3 (D14)<br/><i>INPUT_PULLUP (Actif LOW)</i>"]
        T["<b>TRAITER</b><br/>Microcontrôleur ESP32<br/>Logique des 8 états<br/>Détection d'incohérences"]
        C["<b>COMMUNIQUER</b><br/>• LCD 16x2 I²C (0x27)<br/>• Voyant V1 (D19) & Buzzer (D5)<br/>• Serveur Web HTTP & API JSON"]
        A -->|"États logiques<br/>0 / 1"| T
        T -->|"Bus I²C (D21/D22)<br/>Wi-Fi / GPIO"| C
    end

    subgraph CE ["🟠 CHAÎNE D'ÉNERGIE"]
        direction LR
        AL["<b>ALIMENTER</b><br/>Source 5 V DC<br/><i>(Rail VIN / Alim externe)</i>"]
        D["<b>DISTRIBUER</b><br/>2 Modules Relais 5 V<br/><i>Contacts NO / COM</i>"]
        CV["<b>CONVERTIR</b><br/>2 Pompes de vidange<br/>P1 (D25) & P2 (D18)"]
        AL --> D
        D --> CV
    end

    T -->|"Ordres de commande<br/>3,3 V (D25 / D18)"| D
    CV -->|"Évacuation de l'eau"| OUT(("Citerne<br/>sécurisée"))
```

---

## 2. 🔌 Architecture Matérielle et Brochage (ESP32 DevKit V1)

| Repère | Désignation | Type | Broche ESP32 | Configuration / État actif |
| :--- | :--- | :--- | :--- | :--- |
| **N1** | Détecteur niveau 1 (bas) | Entrée numérique | `D4` (GPIO 4) | `INPUT_PULLUP` → Actif à `LOW` (fermé vers GND) |
| **N2** | Détecteur niveau 2 (intermédiaire) | Entrée numérique | `D27` (GPIO 27) | `INPUT_PULLUP` → Actif à `LOW` (fermé vers GND) |
| **N3** | Détecteur niveau 3 (critique) | Entrée numérique | `D14` (GPIO 14) | `INPUT_PULLUP` → Actif à `LOW` (fermé vers GND) |
| **P1** | Pompe 1 + LED verte 1 + Relais 1 | Sortie numérique | `D25` (GPIO 25) | Actif à `HIGH` (3,3 V) |
| **P2** | Pompe 2 + LED verte 2 + Relais 2 | Sortie numérique | `D18` (GPIO 18) | Actif à `HIGH` (3,3 V) |
| **V1** | Voyant rouge d'alarme critique | Sortie numérique | `D19` (GPIO 19) | Actif à `HIGH` (3,3 V) |
| **BZ1** | Buzzer / sirène d'alerte | Sortie numérique | `D5` (GPIO 5) | Actif à `HIGH` (3,3 V) |
| **LCD** | Afficheur LCD 16 × 2 | Bus série I²C | `SDA: D21` / `SCL: D22` | Adresse I²C `0x27` (Alimentation 5 V `VIN`) |

### Justifications techniques clés
* **Pourquoi `INPUT_PULLUP` ?** La résistance interne de tirage au `+3,3 V` évite tout état électrique flottant. Au repos l'entrée vaut `HIGH`, et lorsque le capteur se ferme vers la masse (`GND`), elle passe à `LOW`. Le code convertit cet état électrique en variable logique (`true` = seuil atteint).
* **Pourquoi des relais ?** Une broche GPIO de l'ESP32 (3,3 V / ~12-40 mA max) ne peut pas alimenter un moteur. Les modules relais assurent l'isolation galvanique et commutent la puissance des pompes via leurs contacts Normalement Ouverts (`NO`).
* **Rôle du bus I²C :** Réduit le câblage de l'écran LCD à deux lignes : `SDA` (GPIO 21, transfert bidirectionnel des données) et `SCL` (GPIO 22, signal d'horloge synchrone).

---

## 3. ⚙️ Table de Fonctionnement et Stratégie d'État Sûr

| État de la citerne | N1 | N2 | N3 | Pompe 1 (P1) | Pompe 2 (P2) | Voyant (V1) | Sirène (BZ1) | Affichage LCD (Ligne 1 / Ligne 2) |
| :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| **Niveau 0 – Bas** | 0 | 0 | 0 | OFF | OFF | OFF | OFF | `CITERNE:NIVEAU 0` / `P1:OFF P2:OFF` |
| **Niveau 1 – Seuil 1** | 1 | 0 | 0 | **ON** | OFF | OFF | OFF | `CITERNE:NIVEAU 1` / `P1:ON  P2:OFF` |
| **Niveau 2 – Seuil 2** | 1 | 1 | 0 | **ON** | **ON** | OFF | OFF | `CITERNE:NIVEAU 2` / `P1:ON  P2:ON` |
| **Niveau 3 – Critique** | 1 | 1 | 1 | **ON** | **ON** | **ON** | **ON** | `ALERTE CRITIQUE!` / `P1:ON P2:ON ALM!` |
| **Défaut Capteur** *(ex: 0,1,0)* | 0 | 1 | 0 | **ON*** | **ON*** | **ON*** | **ON*** | `ERREUR NIVEAU   ` / `DEFAUT CAPTEUR` |

> **🛡️ Justification de l'état sûr :** Les seules combinaisons physiquement cohérentes sont `000`, `100`, `110` et `111`. En cas d'anomalie (ex. `010` : capteur N2 actif alors que N1 est inactif, traduisant un flotteur bloqué ou un fil coupé), le système force la mise en marche des **deux pompes** et des **alarmes**. Ce choix élimine tout risque de débordement si l'eau a réellement atteint N2, tout en alertant immédiatement l'opérateur.

---

## 4. 🧠 Architecture Logicielle (Explication du Code)

Le programme `sketch.ino` est structuré en fonctions dédiées pour garantir lisibilité et maintenabilité :

| Fonction / Bloc | Rôle dans le programme | Détail technique important |
| :--- | :--- | :--- |
| **`setup()`** | Initialisation matérielle et réseau | Configure les GPIO, démarre le LCD (`0x27`) et lance une connexion Wi-Fi **non bloquante** (timeout de 3 s) pour fonctionner même hors-ligne sous Mokxi. |
| **`lireDetecteurs()`** | Acquisition des 3 capteurs | Lit `D4`, `D27`, `D14` et inverse la logique (`== LOW`) pour obtenir des booléens métier (`n1Atteint`, `n2Atteint`, `n3Atteint`). |
| **`evaluerLogique()`** | Automate d'états et sécurité | Teste les 4 états normaux dans l'ordre, et bascule dans le `else` (état sûr) pour toute combinaison incohérente (`001`, `010`, `011`, `101`). |
| **`piloterSorties()`** | Commande des actionneurs | Applique les états calculés sur `D25`, `D18`, `D19` et `D5` via `digitalWrite()`. |
| **`actualiserLCD()`** | Affichage local anti-scintillement | Compare le nouveau texte avec `dernierAffichage` et n'écrit sur le bus I²C qu'en cas de changement réel. |
| **`envoyerPageWeb()` & `envoyerApiStatus()`** | Supervision Web consultative | Sert la page HTML stockée en Flash (`PROGMEM`) sur `/` et expose les données temps réel au format JSON sur `/api/status` (rafraîchissement JS toutes les 1000 ms, **aucune commande manuelle**). |

---

## 5. 💻 Code Source Complet (`sketch.ino`)

> ⚠️ **Sécurité :** Aucun identifiant ou mot de passe Wi-Fi personnel n'est présent dans ce dépôt (utilisation d'identifiants fictifs de test `Wokwi-GUEST`).

```cpp
#include <WiFi.h>                 // Connexion Wi-Fi de l'ESP32
#include <WebServer.h>            // Serveur HTTP embarqué (port 80)
#include <Wire.h>                 // Bus série I2C (SDA = 21, SCL = 22)
#include <LiquidCrystal_I2C.h>    // Écran LCD 16x2 I2C

// Identifiants Wi-Fi fictifs / de test (aucun secret exposé sur GitHub)
const char* WIFI_SSID = "Wokwi-GUEST";
const char* WIFI_PASS = "";

// Broches des détecteurs de niveau (INPUT_PULLUP -> contact fermé vers GND = LOW)
const int PIN_N1 = 4;             // Détecteur niveau 1 (bas)
const int PIN_N2 = 27;            // Détecteur niveau 2 (intermédiaire)
const int PIN_N3 = 14;            // Détecteur niveau 3 (critique)

// Broches des actionneurs et signalisations (actif à HIGH = 3,3 V)
const int PIN_P1  = 25;           // Commande Pompe 1 (LED verte 1 + Relais 1)
const int PIN_V1  = 19;           // Voyant rouge d'alarme critique
const int PIN_P2  = 18;           // Commande Pompe 2 (LED verte 2 + Relais 2)
const int PIN_BZ1 = 5;            // Buzzer / sirène d'alerte

LiquidCrystal_I2C lcd(0x27, 16, 2);
WebServer server(80);

// Variables d'état fonctionnel partagées entre l'automatisme, le LCD et la page Web
bool n1Atteint = false, n2Atteint = false, n3Atteint = false;
bool pompe1Marche = false, pompe2Marche = false, voyantAllume = false, sireneActive = false;
String etatCiterne = "NIVEAU 0";
bool alerteCritique = false, defautCapteur = false;

// Page Web consultative hébergée par l'ESP32 (stockée en mémoire Flash PROGMEM)
const char PAGE_WEB[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Supervision Citerne - ESP32</title>
  <style>
    body { font-family: Arial, sans-serif; background: #f0f4f8; color: #1e293b; text-align: center; padding: 20px; }
    .conteneur { background: #ffffff; max-width: 500px; margin: auto; padding: 24px; border-radius: 10px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
    .etat { font-size: 1.3em; font-weight: bold; padding: 14px; border-radius: 6px; background: #e2e8f0; margin: 14px 0; }
    .alerte { background: #fee2e2; color: #b91c1c; border: 2px solid #ef4444; }
    table { width: 100%; border-collapse: collapse; margin-top: 12px; }
    th, td { padding: 10px; border-bottom: 1px solid #cbd5e1; text-align: left; }
    th { background: #f8fafc; }
  </style>
</head>
<body>
  <div class="conteneur">
    <h2>Supervision de la Citerne</h2>
    <p><em>Page consultative – Actualisation automatique toutes les secondes</em></p>
    <div id="niveau" class="etat">Chargement...</div>
    <div id="bandeauAlerte" class="etat alerte" style="display:none;">ALERTE : NIVEAU CRITIQUE OU ANOMALIE</div>
    <table>
      <tr><th>Équipement</th><th>État</th></tr>
      <tr><td>Pompe 1 (P1)</td><td id="p1">-</td></tr>
      <tr><td>Pompe 2 (P2)</td><td id="p2">-</td></tr>
      <tr><td>Voyant rouge (V1)</td><td id="v1">-</td></tr>
      <tr><td>Sirène (BZ1)</td><td id="bz1">-</td></tr>
    </table>
  </div>
  <script>
    function actualiser() {
      fetch('/api/status')
        .then(rep => rep.json())
        .then(data => {
          document.getElementById('niveau').innerText = data.niveau;
          document.getElementById('p1').innerText = data.p1 ? 'MARCHE' : 'ARRÊT';
          document.getElementById('p2').innerText = data.p2 ? 'MARCHE' : 'ARRÊT';
          document.getElementById('v1').innerText = data.v1 ? 'ALLUMÉ' : 'ÉTEINT';
          document.getElementById('bz1').innerText = data.bz1 ? 'ACTIVÉE' : 'ARRÊT';
          document.getElementById('bandeauAlerte').style.display = (data.critique || data.erreur) ? 'block' : 'none';
        })
        .catch(() => {});
    }
    setInterval(actualiser, 1000);
    actualiser();
  </script>
</body>
</html>
)rawliteral";

void lireDetecteurs() {
  n1Atteint = (digitalRead(PIN_N1) == LOW);
  n2Atteint = (digitalRead(PIN_N2) == LOW);
  n3Atteint = (digitalRead(PIN_N3) == LOW);
}

void evaluerLogique() {
  alerteCritique = false;
  defautCapteur = false;

  if (!n1Atteint && !n2Atteint && !n3Atteint) {
    etatCiterne = "NIVEAU 0";
    pompe1Marche = pompe2Marche = voyantAllume = sireneActive = false;
  } else if (n1Atteint && !n2Atteint && !n3Atteint) {
    etatCiterne = "NIVEAU 1";
    pompe1Marche = true; pompe2Marche = voyantAllume = sireneActive = false;
  } else if (n1Atteint && n2Atteint && !n3Atteint) {
    etatCiterne = "NIVEAU 2";
    pompe1Marche = pompe2Marche = true; voyantAllume = sireneActive = false;
  } else if (n1Atteint && n2Atteint && n3Atteint) {
    etatCiterne = "NIVEAU CRITIQUE";
    alerteCritique = pompe1Marche = pompe2Marche = voyantAllume = sireneActive = true;
  } else {
    etatCiterne = "ERREUR NIVEAU";
    defautCapteur = pompe1Marche = pompe2Marche = voyantAllume = sireneActive = true;
  }
}

void piloterSorties() {
  digitalWrite(PIN_P1,  pompe1Marche ? HIGH : LOW);
  digitalWrite(PIN_P2,  pompe2Marche ? HIGH : LOW);
  digitalWrite(PIN_V1,  voyantAllume ? HIGH : LOW);
  digitalWrite(PIN_BZ1, sireneActive ? HIGH : LOW);
}

void actualiserLCD() {
  static String dernierAffichage = "";
  String ligne1 = defautCapteur ? "ERREUR NIVEAU   " : (alerteCritique ? "ALERTE CRITIQUE!" : "CITERNE:" + etatCiterne);
  String ligne2 = defautCapteur ? "DEFAUT CAPTEUR  " : (alerteCritique ? "P1:ON P2:ON ALM!" : String("P1:") + (pompe1Marche ? "ON " : "OFF") + " P2:" + (pompe2Marche ? "ON " : "OFF"));

  while (ligne1.length() < 16) ligne1 += " ";
  while (ligne2.length() < 16) ligne2 += " ";

  String actuel = ligne1.substring(0, 16) + ligne2.substring(0, 16);
  if (actuel != dernierAffichage) {
    lcd.setCursor(0, 0); lcd.print(ligne1.substring(0, 16));
    lcd.setCursor(0, 1); lcd.print(ligne2.substring(0, 16));
    dernierAffichage = actuel;
  }
}

void envoyerPageWeb() { server.send(200, "text/html", PAGE_WEB); }

void envoyerApiStatus() {
  String json = "{\"niveau\":\"" + etatCiterne + "\",\"p1\":" + String(pompe1Marche ? "true" : "false") +
                ",\"p2\":" + String(pompe2Marche ? "true" : "false") + ",\"v1\":" + String(voyantAllume ? "true" : "false") +
                ",\"bz1\":" + String(sireneActive ? "true" : "false") + ",\"critique\":" + String(alerteCritique ? "true" : "false") +
                ",\"erreur\":" + String(defautCapteur ? "true" : "false") + "}";
  server.send(200, "application/json", json);
}

void setup() {
  Serial.begin(115200);
  pinMode(PIN_N1, INPUT_PULLUP); pinMode(PIN_N2, INPUT_PULLUP); pinMode(PIN_N3, INPUT_PULLUP);
  pinMode(PIN_P1, OUTPUT); pinMode(PIN_P2, OUTPUT); pinMode(PIN_V1, OUTPUT); pinMode(PIN_BZ1, OUTPUT);

  lcd.init();
  lcd.backlight();
  lcd.setCursor(0, 0);
  lcd.print("Connexion WiFi..");

  // Connexion Wi-Fi non bloquante (timeout 3 s pour fonctionnement hors-ligne Mokxi)
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  int tentatives = 0;
  while (WiFi.status() != WL_CONNECTED && tentatives < 10) {
    delay(300);
    tentatives++;
  }

  server.on("/", envoyerPageWeb);
  server.on("/api/status", envoyerApiStatus);
  server.begin();
}

void loop() {
  lireDetecteurs();
  evaluerLogique();
  piloterSorties();
  actualiserLCD();
  server.handleClient();
  delay(50);
}
```

---

## 6. ✅ Validation : Tableau des 8 Essais Réalisés

| # | Scénario testé | N1, N2, N3 | Sorties observées (LEDs, Relais, Pompes) | Affichage LCD | Verdict |
| :-: | :--- | :-: | :--- | :--- | :-: |
| 1 | **Niveau 0 – Bas** | `0, 0, 0` | Tout OFF (Relais ouverts) | `CITERNE:NIVEAU 0` / `P1:OFF P2:OFF` | ✅ Conforme |
| 2 | **Niveau 1** | `1, 0, 0` | P1 ON (LED1 + Relais1 + Pompe1), P2 OFF | `CITERNE:NIVEAU 1` / `P1:ON  P2:OFF` | ✅ Conforme |
| 3 | **Niveau 2** | `1, 1, 0` | P1 ON, P2 ON (2 Relais + 2 Pompes), Alarme OFF | `CITERNE:NIVEAU 2` / `P1:ON  P2:ON` | ✅ Conforme |
| 4 | **Niveau critique** | `1, 1, 1` | P1 ON, P2 ON, V1 ON (LED rouge), BZ1 ON | `ALERTE CRITIQUE!` / `P1:ON P2:ON ALM!` | ✅ Conforme |
| 5 | **Retour 3 → 2** | `1, 1, 0` | V1 OFF, BZ1 OFF, P1 ON et P2 ON maintenus | `CITERNE:NIVEAU 2` / `P1:ON  P2:ON` | ✅ Conforme |
| 6 | **Retour 2 → 1** | `1, 0, 0` | P2 OFF (Relais2 + Pompe2 arrêtés), P1 ON | `CITERNE:NIVEAU 1` / `P1:ON  P2:OFF` | ✅ Conforme |
| 7 | **Retour 1 → 0** | `0, 0, 0` | Arrêt complet de toutes les sorties | `CITERNE:NIVEAU 0` / `P1:OFF P2:OFF` | ✅ Conforme |
| 8 | **État incohérent** | `0, 1, 0` | Défaut détecté → État sûr (P1+P2+V1+BZ1 ON) | `ERREUR NIVEAU   ` / `DEFAUT CAPTEUR` | ✅ Conforme |

---

## 7. ⚠️ Remarques Techniques et Précautions Réelles

* **Environnement Mokxi (Supervision Web) :** Dans la version gratuite de Mokxi utilisée, la pile réseau Wi-Fi virtuelle n'est pas active pour ouvrir le panneau Web intégré. Le code serveur HTTP (`/` et `/api/status`) est néanmoins complet et directement opérationnel sur une carte ESP32 physique.
* **Sécurité électrique sur maquette réelle :**
  * Ne jamais alimenter directement une pompe ou une bobine de relais de puissance depuis une sortie GPIO 3,3 V.
  * Utiliser une alimentation basse tension dédiée (5 V à 12 V DC) commutée via les contacts `NO`/`COM` des relais, avec protection contre les surtensions inductives (diode de roue libre).
  * Ne jamais raccorder de pompe secteur 230 V dans le cadre de ce TP.

---

## 8. 🚀 Consignes pour Lancer le Projet

1. **En simulation :** Ouvrir le lien [Mokxi](https://app.mokxi.com/p/wu903ZYUOd8c37sP), cliquer sur **Start** et basculer les 3 interrupteurs `N1`, `N2`, `N3` (gauche = actif, droite = inactif).
2. **Sur carte réelle :** Ouvrir `sketch.ino` dans l'IDE Arduino (avec la carte *ESP32 Dev Module* et la bibliothèque `LiquidCrystal_I2C`), renseigner les identifiants Wi-Fi locaux, téléverser, puis consulter l'adresse IP de l'ESP32 depuis un navigateur Web.
````[cite: 12]
