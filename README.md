# Gestion automatisée et supervision d'une citerne (ESP32)

Projet réalisé dans le cadre du **BTS CIEL**.  
L'objectif est de surveiller le niveau d'eau d'une citerne à l'aide de trois détecteurs (`N1`, `N2`, `N3`) afin de piloter automatiquement deux pompes de vidange, déclencher une alarme locale en cas de niveau critique et proposer une page Web consultative hébergée par l'ESP32.

**Lien vers la simulation Mokxi :** https://app.mokxi.com/p/wu903ZYUOd8c37sP

---

## 1. Chaîne d'information et chaîne d'énergie

```mermaid
flowchart LR
    subgraph Info ["Chaîne d'information"]
        direction LR
        A["Acquérir<br/>Détecteurs N1, N2, N3<br/>(INPUT_PULLUP)"] --> T["Traiter<br/>ESP32 DevKit V1<br/>Logique & sécurité"]
        T --> C["Communiquer<br/>LCD I²C (0x27), V1, BZ1<br/>Serveur Web HTTP"]
    end

    subgraph Energie ["Chaîne d'énergie"]
        direction LR
        AL["Alimenter<br/>5 V DC"] --> D["Distribuer<br/>2 Relais 5 V (NO/COM)"]
        D --> CV["Convertir<br/>Pompes P1 et P2"]
    end

    T -->|"Ordres 3,3 V (D25 / D18)"| D
```

---

## 2. Matériel et câblage (ESP32 DevKit V1)

| Repère | Composant | Type | Broche ESP32 | État actif / Remarque |
| :--- | :--- | :--- | :--- | :--- |
| **N1** | Détecteur niveau 1 (bas) | Entrée | `D4` | `INPUT_PULLUP` (actif à `LOW` vers GND) |
| **N2** | Détecteur niveau 2 | Entrée | `D27` | `INPUT_PULLUP` (actif à `LOW` vers GND) |
| **N3** | Détecteur niveau 3 (critique) | Entrée | `D14` | `INPUT_PULLUP` (actif à `LOW` vers GND) |
| **P1** | Pompe 1 + LED verte 1 + Relais 1 | Sortie | `D25` | Actif à `HIGH` (3,3 V) |
| **P2** | Pompe 2 + LED verte 2 + Relais 2 | Sortie | `D18` | Actif à `HIGH` (3,3 V) |
| **V1** | Voyant rouge d'alarme | Sortie | `D19` | Actif à `HIGH` (3,3 V) |
| **BZ1** | Buzzer / sirène | Sortie | `D5` | Actif à `HIGH` (3,3 V) |
| **LCD** | Afficheur LCD 16 × 2 | Bus I²C | `D21` (SDA) / `D22` (SCL) | Adresse `0x27`, alimenté en 5 V (`VIN`) |

* **Entrées en `INPUT_PULLUP` :** la résistance interne évite les états flottants. Un contact fermé vers `GND` est lu à `LOW` puis converti en variable logique (`true`) dans le programme.
* **Bus I²C :** limite le câblage du LCD à deux fils (`SDA` pour les données, `SCL` pour l'horloge).
* **Relais 5 V :** assurent l'interface de puissance, les sorties GPIO 3,3 V de l'ESP32 ne pouvant pas alimenter directement des moteurs.

---

## 3. Fonctionnement et état sûr

| État | N1, N2, N3 | Pompe 1 | Pompe 2 | Voyant V1 | Sirène BZ1 | Affichage LCD |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Niveau 0 – Bas** | `0, 0, 0` | OFF | OFF | OFF | OFF | `CITERNE:NIVEAU 0` / `P1:OFF P2:OFF` |
| **Niveau 1** | `1, 0, 0` | **ON** | OFF | OFF | OFF | `CITERNE:NIVEAU 1` / `P1:ON  P2:OFF` |
| **Niveau 2** | `1, 1, 0` | **ON** | **ON** | OFF | OFF | `CITERNE:NIVEAU 2` / `P1:ON  P2:ON` |
| **Niveau critique** | `1, 1, 1` | **ON** | **ON** | **ON** | **ON** | `ALERTE CRITIQUE!` / `P1:ON P2:ON ALM!` |
| **Défaut capteur** | ex. `0, 1, 0` | **ON** | **ON** | **ON** | **ON** | `ERREUR NIVEAU   ` / `DEFAUT CAPTEUR` |

**Choix de l'état sûr :** les seules combinaisons cohérentes sont `000`, `100`, `110` et `111`. Si une combinaison impossible apparaît (par exemple `N2` actif sans `N1`), le système signale un défaut capteur et active les deux pompes ainsi que l'alarme pour éviter tout risque de débordement.

---

## 4. Organisation du code (`sketch.ino`)

Le programme est découpé en fonctions simples pour rester lisible :
* `lireDetecteurs()` : lit les trois entrées et convertit l'état électrique (`LOW`) en état logique.
* `evaluerLogique()` : détermine le niveau de la citerne et détecte les combinaisons incohérentes.
* `piloterSorties()` : applique les commandes sur les broches des relais/LEDs et de l'alarme.
* `actualiserLCD()` : met à jour l'écran I²C uniquement lorsque le texte change (évite le scintillement).
* `envoyerPageWeb()` et `envoyerApiStatus()` : servent la page HTML consultative (`/`) et les données JSON (`/api/status`) rafraîchies toutes les secondes.

> **Note sécurité :** aucun mot de passe Wi-Fi réel n'est présent dans ce dépôt (utilisation d'identifiants de test `Wokwi-GUEST`).

```cpp
#include <WiFi.h>                 // Connexion Wi-Fi de l'ESP32
#include <WebServer.h>            // Serveur HTTP embarqué (port 80)
#include <Wire.h>                 // Bus série I2C (SDA = 21, SCL = 22)
#include <LiquidCrystal_I2C.h>    // Écran LCD 16x2 I2C

// Identifiants Wi-Fi de test (aucun mot de passe personnel)
const char* WIFI_SSID = "Wokwi-GUEST";
const char* WIFI_PASS = "";

// Broches des détecteurs (INPUT_PULLUP -> actif à LOW)
const int PIN_N1 = 4;
const int PIN_N2 = 27;
const int PIN_N3 = 14;

// Broches des sorties (actif à HIGH)
const int PIN_P1  = 25;           // LED verte 1 + Relais 1 (Pompe 1)
const int PIN_V1  = 19;           // LED rouge (Alarme critique)
const int PIN_P2  = 18;           // LED verte 2 + Relais 2 (Pompe 2)
const int PIN_BZ1 = 5;            // Buzzer

LiquidCrystal_I2C lcd(0x27, 16, 2);
WebServer server(80);

// Variables d'état partagées
bool n1Atteint = false, n2Atteint = false, n3Atteint = false;
bool pompe1Marche = false, pompe2Marche = false, voyantAllume = false, sireneActive = false;
String etatCiterne = "NIVEAU 0";
bool alerteCritique = false, defautCapteur = false;

// Page Web consultative (aucune commande manuelle)
const char PAGE_WEB[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Supervision Citerne - ESP32</title>
  <style>
    body { font-family: Arial, sans-serif; background: #f0f4f8; color: #1e293b; text-align: center; padding: 20px; }
    .conteneur { background: #fff; max-width: 480px; margin: auto; padding: 20px; border-radius: 8px; box-shadow: 0 2px 6px rgba(0,0,0,0.1); }
    .etat { font-size: 1.2em; font-weight: bold; padding: 12px; border-radius: 6px; background: #e2e8f0; margin: 12px 0; }
    .alerte { background: #fee2e2; color: #b91c1c; border: 2px solid #ef4444; }
    table { width: 100%; border-collapse: collapse; margin-top: 10px; }
    th, td { padding: 8px; border-bottom: 1px solid #cbd5e1; text-align: left; }
  </style>
</head>
<body>
  <div class="conteneur">
    <h2>Supervision de la Citerne</h2>
    <p><em>Mode consultation uniquement – Actualisation : 1 s</em></p>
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
        .then(r => r.json())
        .then(d => {
          document.getElementById('niveau').innerText = d.niveau;
          document.getElementById('p1').innerText = d.p1 ? 'MARCHE' : 'ARRÊT';
          document.getElementById('p2').innerText = d.p2 ? 'MARCHE' : 'ARRÊT';
          document.getElementById('v1').innerText = d.v1 ? 'ALLUMÉ' : 'ÉTEINT';
          document.getElementById('bz1').innerText = d.bz1 ? 'ACTIVÉE' : 'ARRÊT';
          document.getElementById('bandeauAlerte').style.display = (d.critique || d.erreur) ? 'block' : 'none';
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
  String l1 = defautCapteur ? "ERREUR NIVEAU   " : (alerteCritique ? "ALERTE CRITIQUE!" : "CITERNE:" + etatCiterne);
  String l2 = defautCapteur ? "DEFAUT CAPTEUR  " : (alerteCritique ? "P1:ON P2:ON ALM!" : String("P1:") + (pompe1Marche ? "ON " : "OFF") + " P2:" + (pompe2Marche ? "ON " : "OFF"));

  while (l1.length() < 16) l1 += " ";
  while (l2.length() < 16) l2 += " ";

  String actuel = l1.substring(0, 16) + l2.substring(0, 16);
  if (actuel != dernierAffichage) {
    lcd.setCursor(0, 0); lcd.print(l1.substring(0, 16));
    lcd.setCursor(0, 1); lcd.print(l2.substring(0, 16));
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

  // Connexion Wi-Fi non bloquante (3 s max) pour fonctionnement hors-ligne sous Mokxi
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  int essais = 0;
  while (WiFi.status() != WL_CONNECTED && essais < 10) {
    delay(300);
    essais++;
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

## 5. Validation (8 essais)

| Essai | N1, N2, N3 | Résultat observé | Statut |
| :--- | :---: | :--- | :---: |
| 1. Niveau 0 | `0, 0, 0` | Tout OFF | Conforme |
| 2. Niveau 1 | `1, 0, 0` | P1 ON (LED1 + Relais1 + Pompe1), P2 OFF | Conforme |
| 3. Niveau 2 | `1, 1, 0` | P1 ON, P2 ON, Alarme OFF | Conforme |
| 4. Niveau critique | `1, 1, 1` | P1 ON, P2 ON, V1 ON, BZ1 ON, LCD `ALERTE CRITIQUE!` | Conforme |
| 5. Retour 3 → 2 | `1, 1, 0` | Alarme coupée, P1 et P2 maintenues | Conforme |
| 6. Retour 2 → 1 | `1, 0, 0` | P2 arrêtée, P1 maintenue | Conforme |
| 7. Retour 1 → 0 | `0, 0, 0` | Arrêt complet | Conforme |
| 8. État incohérent | `0, 1, 0` | Défaut détecté, LCD `ERREUR NIVEAU`, état sûr appliqué | Conforme |

---

## 6. Lancer le projet et remarques

* **En simulation :** ouvrir le lien Mokxi, cliquer sur **Start** et basculer les interrupteurs `N1`, `N2`, `N3` (gauche = 1, droite = 0).
* **Supervision Web :** dans la version gratuite de Mokxi utilisée, la pile Wi-Fi virtuelle n'est pas active. Le serveur HTTP (`/` et `/api/status`) est prêt à être testé directement sur une carte ESP32 réelle.
* **Précautions sur montage réel :** utiliser une alimentation basse tension dédiée (5 V–12 V DC) pour les pompes via les relais, prévoir une protection contre les surtensions inductives et ne jamais raccorder de pompe secteur 230 V.
