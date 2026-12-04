# 🌫️ ZPH02 PM2.5 Air Quality Monitor (ESP32)

Dieses Repository enthält den Schaltplan, die Aufbauanleitung und den Arduino-Sketch zur sicheren Anbindung des **Winsen ZPH02 PM2.5 Feinstaubsensors** an ein **Esp32** Board (ESP32 im Arduino-UNO-Formfaktor) über das PWM-Signal.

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
![Hardware Wiring Diagram](./sketch.svg)

```mermaid
flowchart LR
    Sensor["🌫️ ZPH02 Sensor (5V)"]
    Wemos5V["⚡ Wemos 5V Pin"]
    WemosGND["⏚ Wemos GND Pin"]
    R1["🔌 Widerstand R1 (1 kΩ)"]
    Knoten(("Verbindungspunkt\n(3.33V sicher)"))
    R2["🔌 Widerstand R2 (2 kΩ)"]
    WemosD4["📟 Wemos Pin D4 (IO17)"]

    Sensor -- "VCC (+5V)" --> Wemos5V
    Sensor -- "GND" --> WemosGND
    Sensor -- "PWM PM2.5 (5V)" --> R1
    R1 --> Knoten
    Knoten -- "3.33V Signal" --> WemosD4
    Knoten --> R2
    R2 -- "Masse" --> WemosGND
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
