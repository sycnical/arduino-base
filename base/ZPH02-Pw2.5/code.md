# 🌫️ ZPH02 PM2.5 Air Quality Monitor (ESP32)

![Platform](https://shields.io)
![Framework](https://shields.io)
![Sensor](https://shields.io)
![Copyright](https://shields.io)

Dieses Repository enthält den Schaltplan, die Aufbauanleitung und den Arduino-Sketch zur sicheren Anbindung des **Winsen ZPH02 PM2.5 Feinstaubsensors** an ein **Wemos D1 R32** Board (ESP32 im Arduino-UNO-Formfaktor) über das PWM-Signal.

---

## ⚠️ Sicherheitshinweis (Spannungspegel)

> **Wichtig:** Der ZPH02 arbeitet mit **5V Logikpegel**, während die GPIO-Pins des ESP32 (Wemos D1 R32) ausschließlich für **3.3V** ausgelegt sind.  
> Schließe die Datenleitung des Sensors **niemals ohne Spannungsteiler oder Level-Shifter** dauerhaft direkt an den ESP32 an, da der GPIO-Pin sonst beschädigt werden kann.

---

## 📋 Inhaltsverzeichnis

1. [Benötigte Hardware](#-benötigte-hardware)
2. [Schaltplan & Verkabelung](#-schaltplan--verkabelung)
3. [Repository-Struktur](#-repository-struktur)
4. [Installation & Einrichtung](#-installation--einrichtung)
5. [Arduino-Sketch](#-arduino-sketch)
6. [Fehlerbehebung & Tipps](#-fehlerbehebung--tipps)
7. [Copyright & Nutzungsrechte](#-copyright--nutzungsrechte)

---

## 🛠 Benötigte Hardware

| Komponente | Spezifikation / Hinweis | Menge |
| :--- | :--- | :---: |
| **Mikrocontroller** | Wemos D1 R32 (ESP32) | 1× |
| **Feinstaubsensor** | Winsen ZPH02 (PM2.5) | 1× |
| **Widerstand R₁** | **1 kΩ** (für Spannungsteiler) | 1× |
| **Widerstand R₂** | **2 kΩ** *(alternativ 2.2 kΩ)* (für Spannungsteiler) | 1× |
| **Zubehör** | Jumper-Kabel (Dupont) & Breadboard | div. |

---

## 🔌 Schaltplan & Verkabelung

### 1. Spannungsteiler (5V ➔ 3.3V)
Mit R₁ = 1 kΩ und R₂ = 2 kΩ wird das 5V-PWM-Signal des Sensors sicher auf **ca. 3.33V** reduziert:

\[U_{\text{out}} = U_{\text{in}} \cdot \frac{R_2}{R_1 + R_2} = 5\,\text{V} \cdot \frac{2\,\text{k}\Omega}{1\,\text{k}\Omega + 2\,\text{k}\Omega} \approx 3.33\,\text{V}\]

```text
ZPH02 [PWM PM2.5] ────[ 1 kΩ (R1) ]────┬────[ 2 kΩ (R2) ]──── GND
                                       │
                                       └────▶ Wemos D1 R32 [Pin D4 / IO17]
```

<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="560px" height="299.84px" viewBox="0.00 0.00 560.00 299.84" class="graphviz-svg" role="group" aria-label="Flussdiagramm">
<g id="HardwareWiring" class="graph" transform="scale(1 1) rotate(0) translate(4 295.84)">
<polygon fill="transparent" stroke="transparent" points="-4,4 -4,-295.84 556,-295.84 556,4 -4,4"></polygon>
<g id="HardwareWiring" class="cluster">

<rect class="custom-shape graphviz-cluster-shape light" x="8" y="-110.80000305175781" width="536" height="102.80000305175781" rx="16" ry="16" style="stroke: rgb(154, 160, 166); stroke-dasharray: 5, 2;"></rect><polygon fill="none" stroke="none" stroke-dasharray="5,2" points="8,-8 8,-110.8 544,-110.8 544,-8 8,-8"></polygon>
<text text-anchor="middle" x="276" y="-94.2" font-family="Times,serif" font-size="14.00" fill="#31323d" class="graphviz-node-text-title">Wemos D1 R32 (ESP32)</text>
</g>
<!-- zph02_sensor -->
<g id="HardwareWiring_node1" class="node stadium_pill">

<rect class="custom-shape graphviz-cluster-shape light" x="174.5" y="-291.8399963378906" width="167" height="48" rx="24" ry="24" style="fill: rgb(240, 242, 245); stroke: rgb(228, 230, 235);"></rect><path fill="none" stroke="none" d="M329.5,-291.84C329.5,-291.84 186.5,-291.84 186.5,-291.84 180.5,-291.84 174.5,-285.84 174.5,-279.84 174.5,-279.84 174.5,-255.84 174.5,-255.84 174.5,-249.84 180.5,-243.84 186.5,-243.84 186.5,-243.84 329.5,-243.84 329.5,-243.84 335.5,-243.84 341.5,-249.84 341.5,-255.84 341.5,-255.84 341.5,-279.84 341.5,-279.84 341.5,-285.84 335.5,-291.84 329.5,-291.84"></path>
<text text-anchor="middle" x="258" y="-271.2" font-family="Helvetica,sans-Serif" font-size="11.20" fill="#31323d" class="graphviz-node-text-title">ZPH02 Sensor (5V)</text>
<text text-anchor="middle" x="258" y="-257.76" font-family="Helvetica,sans-Serif" font-size="11.20" fill="#31323d" class="graphviz-node-text-subtitle">Outputs 5V PWM dust data.</text>
</g>
<!-- voltage_divider -->
<g id="HardwareWiring_node2" class="node">

<path fill="#ffeedf" stroke="#ffddba" d="M308.5,-196.32C308.5,-196.32 207.5,-196.32 207.5,-196.32 201.5,-196.32 195.5,-190.32 195.5,-184.32 195.5,-184.32 195.5,-160.32 195.5,-160.32 195.5,-154.32 201.5,-148.32 207.5,-148.32 207.5,-148.32 308.5,-148.32 308.5,-148.32 314.5,-148.32 320.5,-154.32 320.5,-160.32 320.5,-160.32 320.5,-184.32 320.5,-184.32 320.5,-190.32 314.5,-196.32 308.5,-196.32"></path>
<text text-anchor="middle" x="258" y="-175.68" font-family="Helvetica,sans-Serif" font-size="11.20" fill="#663600" class="graphviz-node-text-title">Voltage Divider</text>
<text text-anchor="middle" x="258" y="-162.24" font-family="Helvetica,sans-Serif" font-size="11.20" fill="#663600" class="graphviz-node-text-subtitle">Drops 5V via R1 1kΩ.</text>
</g>
<!-- zph02_sensor&#45;&gt;voltage_divider -->
<g id="HardwareWiring_edge3" class="edge">

<path fill="none" stroke="#ababab" stroke-width="1.5" d="M258,-243.72C258,-232.59 258,-219.04 258,-206.81"></path>
<polygon fill="#ababab" stroke="#ababab" stroke-width="1.5" points="261.5,-206.5 258,-196.5 254.5,-206.5 261.5,-206.5"></polygon>
<text text-anchor="middle" x="294.81" y="-217.2" font-family="Helvetica,sans-Serif" font-size="9.60" fill="#5f6368" transform="translate(-37.210044860839844, -4.564853668212891)" class="graphviz-edge-label light">PWM Signal (5V)</text>
</g>
<!-- wemos_5v -->
<g id="HardwareWiring_node3" class="node">

<path fill="#eff0ff" stroke="#cfd9ff" d="M517,-71C517,-71 399,-71 399,-71 393,-71 387,-65 387,-59 387,-59 387,-35 387,-35 387,-29 393,-23 399,-23 399,-23 517,-23 517,-23 523,-23 529,-29 529,-35 529,-35 529,-59 529,-59 529,-65 523,-71 517,-71"></path>
<text text-anchor="middle" x="458" y="-50.36" font-family="Helvetica,sans-Serif" font-size="11.20" fill="#003bb0" class="graphviz-node-text-title">Wemos 5V Pin</text>
<text text-anchor="middle" x="458" y="-36.92" font-family="Helvetica,sans-Serif" font-size="11.20" fill="#003bb0" class="graphviz-node-text-subtitle">Supplies power to sensor.</text>
</g>
<!-- zph02_sensor&#45;&gt;wemos_5v -->
<g id="HardwareWiring_edge1" class="edge">

<path fill="none" stroke="#ababab" stroke-width="1.5" d="M321.85,-243.74C332.68,-238.59 343.49,-232.61 353,-225.84 403.49,-189.9 433.67,-121.41 447.94,-80.72"></path>
<polygon fill="#ababab" stroke="#ababab" stroke-width="1.5" points="451.34,-81.6 451.23,-71.01 444.71,-79.36 451.34,-81.6"></polygon>
<text text-anchor="middle" x="439.34" y="-169.44" font-family="Helvetica,sans-Serif" font-size="9.60" fill="#5f6368" transform="translate(-38.16480827331543, -2.4831581115722656)" class="graphviz-edge-label light">VCC (+5V)</text>
</g>
<!-- wemos_gnd -->
<g id="HardwareWiring_node4" class="node">

<path fill="#eff0ff" stroke="#cfd9ff" d="M357,-71C357,-71 217,-71 217,-71 211,-71 205,-65 205,-59 205,-59 205,-35 205,-35 205,-29 211,-23 217,-23 217,-23 357,-23 357,-23 363,-23 369,-29 369,-35 369,-35 369,-59 369,-59 369,-65 363,-71 357,-71"></path>
<text text-anchor="middle" x="287" y="-50.36" font-family="Helvetica,sans-Serif" font-size="11.20" fill="#003bb0" class="graphviz-node-text-title">Wemos GND Pin</text>
<text text-anchor="middle" x="287" y="-36.92" font-family="Helvetica,sans-Serif" font-size="11.20" fill="#003bb0" class="graphviz-node-text-subtitle">Provides shared circuit ground.</text>
</g>
<!-- zph02_sensor&#45;&gt;wemos_gnd -->
<g id="HardwareWiring_edge2" class="edge">

<path fill="none" stroke="#ababab" stroke-width="1.5" d="M318.22,-243.72C325.16,-238.78 331.39,-232.88 336,-225.84 362.13,-185.96 358.66,-163.83 343,-118.8 337.9,-104.13 328.35,-90.2 318.57,-78.65"></path>
<polygon fill="#ababab" stroke="#ababab" stroke-width="1.5" points="321.07,-76.19 311.81,-71.04 315.84,-80.84 321.07,-76.19"></polygon>
<text text-anchor="middle" x="365.67" y="-169.44" font-family="Helvetica,sans-Serif" font-size="9.60" fill="#5f6368" transform="translate(-11.063396453857422, 10.264232635498047)" class="graphviz-edge-label light">GND</text>
</g>
<!-- voltage_divider&#45;&gt;wemos_gnd -->
<g id="HardwareWiring_edge5" class="edge">

<path fill="none" stroke="#ababab" stroke-width="1.5" d="M261.55,-148.21C263.1,-139.02 265.06,-128.37 267.23,-118.8 270.04,-106.38 273.67,-92.89 277.04,-81.05"></path>
<polygon fill="#ababab" stroke="#ababab" stroke-width="1.5" points="280.5,-81.71 279.92,-71.13 273.77,-79.76 280.5,-81.71"></polygon>
<text text-anchor="middle" x="304.89" y="-121.68" font-family="Helvetica,sans-Serif" font-size="9.60" fill="#5f6368" transform="translate(-36.96630096435547, 10.789127349853516)" class="graphviz-edge-label light">R2 2kΩ to Ground</text>
</g>
<!-- wemos_d4 -->
<g id="HardwareWiring_node5" class="node stadium_pill">

<rect class="custom-shape graphviz-cluster-shape light" x="23" y="-71" width="164" height="48" rx="24" ry="24" style="fill: rgb(228, 250, 220); stroke: rgb(205, 245, 198);"></rect><path fill="none" stroke="none" d="M175,-71C175,-71 35,-71 35,-71 29,-71 23,-65 23,-59 23,-59 23,-35 23,-35 23,-29 29,-23 35,-23 35,-23 175,-23 175,-23 181,-23 187,-29 187,-35 187,-35 187,-59 187,-59 187,-65 181,-71 175,-71"></path>
<text text-anchor="middle" x="105" y="-50.36" font-family="Helvetica,sans-Serif" font-size="11.20" fill="#025300" class="graphviz-node-text-title">Wemos Pin D4</text>
<text text-anchor="middle" x="105" y="-36.92" font-family="Helvetica,sans-Serif" font-size="11.20" fill="#025300" class="graphviz-node-text-subtitle">Reads safe signal on IO17.</text>
</g>
<!-- voltage_divider&#45;&gt;wemos_d4 -->
<g id="HardwareWiring_edge4" class="edge">

<path fill="none" stroke="#ababab" stroke-width="1.5" d="M210.68,-148.31C201.22,-142.92 191.6,-136.83 183.14,-130.32 163.69,-115.34 144.66,-95.44 130.25,-78.96"></path>
<polygon fill="#ababab" stroke="#ababab" stroke-width="1.5" points="132.74,-76.48 123.57,-71.18 127.43,-81.04 132.74,-76.48"></polygon>
<text text-anchor="middle" x="221.43" y="-121.68" font-family="Helvetica,sans-Serif" font-size="9.60" fill="#5f6368" transform="translate(-53.96802520751953, 7.994220733642578)" class="graphviz-edge-label light">3.33V Safe Signal</text>
</g>
</g>
</svg>

### 2. Gesamtübersicht der Anschlüsse

| ZPH02 Pin | Ziel am Wemos D1 R32 | Beschreibung |
| :--- | :--- | :--- |
| **VCC (+5V)** | **5V** | Stromversorgung für Sensor & interne Heizung |
| **GND** | **GND** | Gemeinsame Masse (Sensor, R₂ und ESP32) |
| **PWM (PM2.5)** | **D4 (IO17)** *(über Spannungsteiler!)* | 1 Hz PWM-Datensignal |
| **Mode** *(falls vorhanden)* | *Unbeschaltet (offen)* | Aktiviert den PWM-Ausgabemodus |

*(Hinweis: Auf dem Wemos D1 R32 entspricht der digitale Pin **D4** dem ESP32-GPIO **17**).*

---

## 📁 Repository-Struktur

Empfohlene Struktur für dein GitHub-Projekt:

```text
zph02-esp32-pm25/
├── README.md                 # Diese Dokumentation
└── src/
    └── zph02_pm25.ino        # Arduino-Sketch
```

---

## 💻 Installation & Einrichtung

1. **Arduino IDE installieren:** Lade die aktuelle [Arduino IDE](https://arduino.cc) herunter.
2. **ESP32-Support hinzufügen:**
   * Gehe zu *Datei → Voreinstellungen* und füge unter *Zusätzliche Boardverwalter-URLs* folgende URL hinzu:  
     `https://githubusercontent.com`
   * Öffne *Werkzeuge → Board → Boardverwalter*, suche nach **esp32** (von Espressif Systems) und installiere das Paket.
3. **Board & Port wählen:**
   * *Werkzeuge → Board → esp32 → **WEMOS D1 R32*** (alternativ **ESP32 Dev Module**).
   * *Werkzeuge → Port* → Entsprechenden COM-Port auswählen.
4. **Code hochladen:** Öffne `src/zph02_pm25.ino` und klicke auf **Hochladen**.

---

## 🚀 Arduino-Sketch

Speichere diesen Code als `zph02_pm25.ino`:

```cpp
/**
 * @file zph02_pm25.ino
 * @brief Auslesen des Winsen ZPH02 PM2.5 Feinstaubsensors via PWM am Wemos D1 R32 (ESP32)
 * @note Hardware-Voraussetzung: Spannungsteiler (1k / 2k Ohm) zwischen Sensor-PWM und GPIO 17
 * @copyright Copyright (c) 2026 [Dein Name / GitHub-Handle]. Alle Rechte vorbehalten.
 */

// Auf dem Wemos D1 R32 entspricht der digitale Pin D4 dem GPIO 17
constexpr uint8_t SENSOR_PIN = 17;

// Timeout für pulseIn in Mikrosekunden (1,5 Sekunden bei 1 Hz PWM-Signal)
constexpr unsigned long PULSE_TIMEOUT_US = 1500000UL;

void setup() {
  Serial.begin(115200);
  pinMode(SENSOR_PIN, INPUT);

  Serial.println(F("================================================"));
  Serial.println(F("ZPH02 PM2.5 Feinstaubsensor initialisiert"));
  Serial.println(F("Hinweis: 1-3 Minuten Aufwaermzeit abwarten."));
  Serial.println(F("================================================"));
}

void loop() {
  // Misst die Dauer des LOW-Impulses in Mikrosekunden
  unsigned long lowDurationUs = pulseIn(SENSOR_PIN, LOW, PULSE_TIMEOUT_US);

  if (lowDurationUs > 0) {
    // Umrechnung in Millisekunden (Zykluszeit bei 1 Hz = 1000 ms)
    float lowTimeMs = lowDurationUs / 1000.0f;

    // Low-Pulse-Occupancy Ratio in Prozent (%)
    float lowRatioPercent = (lowTimeMs / 1000.0f) * 100.0f;

    // Umrechnung in µg/m³ (Messbereich 0–1000 µg/m³ laut Winsen-Datenblatt)
    float pm25Concentration = lowRatioPercent * 10.0f;

    Serial.print(F("PM2.5: "));
    Serial.print(pm25Concentration, 1);
    Serial.print(F(" ug/m3  |  Low-Anteil: "));
    Serial.print(lowRatioPercent, 2);
    Serial.print(F(" % ("));
    Serial.print(lowTimeMs, 1);
    Serial.println(F(" ms)"));
  } else {
    Serial.println(F("[WARNUNG] Kein Signal empfangen! Verkabelung oder Datenleitung pruefen."));
  }

  delay(1000);
}
```

---

## 🔧 Fehlerbehebung & Tipps

* **Serieller Monitor zeigt nichts / unlesbare Zeichen:** Stelle sicher, dass die Baudrate im Seriellen Monitor unten rechts auf **115200** eingestellt ist.
* **Meldung `[WARNUNG] Kein Signal empfangen!`:**
  * Der ZPH02 besitzt zwei Datenleitungen (eines für **PM2.5** und eines für **VOC**). Tausche testweise die beiden Datenkabel am Eingang des Spannungsteilers ($R_1$).
  * Prüfe, ob **GND** des Sensors, $R_2$ und der ESP32 miteinander verbunden sind (Common Ground).
* **Aufwärmphase:** Der Sensor nutzt ein internes Heizelement zur Luftzirkulation. Plausible Messwerte liegen erst nach **1 bis 3 Minuten** Betrieb vor.
* **Umgebungslicht:** Vermeide direkte Sonneneinstrahlung auf die dreieckige Öffnung auf der Sensoroberseite, da Fremdlicht den optischen Sensor stören kann.

---

## © Copyright & Nutzungsrechte

**Copyright © 2026. Alle Rechte vorbehalten.**

Der Quellcode und die Dokumentation in diesem Repository sind urheberrechtlich geschützt. Ohne ausdrückliche schriftliche Genehmigung des Urhebers ist es nicht gestattet, dieses Projekt oder Teile davon zu kopieren, zu verändern, weiterzuverbreiten oder kommerziell zu nutzen.
