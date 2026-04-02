# SX30 (openSX 3.x) – ausführliche Anfänger-Dokumentation

> Ziel: Du sollst die Library wirklich verstehen – vom Interrupt-Timing bis zur praktischen Nutzung in deinen DIY-Decodern.

---

## Inhaltsverzeichnis
1. [Was die Library macht](#1-was-die-library-macht)
2. [Wichtige Arduino-Hintergründe](#2-wichtige-arduino-hintergründe)
3. [Hardware-/Pin-Konzept der SX30](#3-hardware--pin-konzept-der-sx30)
4. [Öffentliche API Schritt für Schritt](#4-öffentliche-api-schritt-für-schritt)
5. [Interne Datenstrukturen und Zustände](#5-interne-datenstrukturen-und-zustände)
6. [ISR-Ablauf (das Herz der Library)](#6-isr-ablauf-das-herz-der-library)
7. [Read-Pfad im Detail (`switchAdr`, `switchData`)](#7-read-pfad-im-detail-switchadr-switchdata)
8. [Write-Pfad im Detail (`checkAndWrite`, `setSX_OUT`)](#8-write-pfad-im-detail-checkandwrite-setsx_out)
9. [Warum der `_channel`-Fix in `switchData()` wichtig ist](#9-warum-der-_channel-fix-in-switchdata-wichtig-ist)
10. [Praktischer Kontext aus den Beispielen](#10-praktischer-kontext-aus-den-beispielen)
11. [Typische Fehlerquellen + Debug-Strategien](#11-typische-fehlerquellen--debug-strategien)
12. [Roadmap für deine nächsten Projekte](#12-roadmap-für-deine-nächsten-projekte)

---

## 1) Was die Library macht

Die SX30-Library dekodiert und schreibt Selectrix-Signale auf einem ATmega328P (Arduino Pro Mini/Nano/Uno kompatibel mit passenden Pins). Hauptaufgaben:

- SX-Busdaten zyklisch einlesen und in einem Kanalpuffer speichern.
- Kanalwerte nach außen bereitstellen (`get(channel)`).
- Gezieltes Schreiben auf den SX-Bus (`set(channel, data)`) mit kollisionsarmem Verhalten.
- TrackBit (Gleisspannungsbit) lesen/setzen.
- Optionale Scope-Trigger-Ausgabe für Timing-Analyse.

Die offizielle Klassenoberfläche steht in `SX30.h` (`init`, `get`, `set`, `writing`, `getTrackBit`, `setTrackBit`, `isr`).

---

## 2) Wichtige Arduino-Hintergründe

### 2.1 Interrupt statt Polling
Selectrix ist zeitkritisch. Deshalb arbeitet SX30 nicht mit `loop()`-Polling, sondern über Hardware-Interrupt auf INT0 (Pin 2). Das reduziert Timing-Jitter.

### 2.2 Warum `attachInterrupt(..., CHANGE)`
SX30 3.0 nutzt **beide Flanken**:

- fallende Flanke: Schreibvorbereitung (`checkAndWrite()`)
- steigende Flanke: Daten einlesen / Zustandsmaschine fortführen

Deshalb muss `CHANGE` verwendet werden (nicht nur `RISING`).

### 2.3 Direkter Portzugriff statt nur `digitalWrite`
SX30 nutzt oft `bitWrite(PORTx, ...)`/`bitRead(PINx, ...)`. Das ist schneller als generische Arduino-APIs und wichtig bei engem Timing.

### 2.4 `volatile` und ISR
`_sx_write_busy` ist `volatile`, weil ISR und Hauptprogramm darauf zugreifen. So verhindert man Compiler-Optimierungen, die den aktuellen Zustand „wegoptimieren“.

---

## 3) Hardware-/Pin-Konzept der SX30

In `SX30.h` sind für ATmega328P die Pins festgelegt:

- `SX_CLK` = Pin 2 (INT0)
- `SX_DATA` = Pin 4
- Scope-Pin = A4
- Output je nach Basisboard:
  - V02.00: zwei Leitungen (`SX_OUTH`, `SX_OUTL`)
  - V01.xx: eine Leitung (`SX_OUT`) via Widerstand

Wichtig ist der Schalter:

```cpp
#define _SXBASISBOARD_ 2
```

Damit wählst du das passende Ausgangsstufen-Modell.

---

## 4) Öffentliche API Schritt für Schritt

### `init()`
- setzt Pinmodi,
- initialisiert Puffer und Zustände,
- aktiviert interne Zustandsmaschine für SYNC-Suche.

### `init(triggerAdr)`
Wie `init()`, aber zusätzlich Scope-Trigger auf `triggerAdr`.

### `get(channel)`
Liest den letzten dekodierten Kanalwert aus `_sx[]`.

### `set(ch, d)`
Plant einen Schreibvorgang für Kanal/Byte ein.
Wenn gerade geschrieben wird (`_sx_write_busy`), kommt Fehlercode `1` (busy), sonst `0`.

### `writing()`
Liefert busy-Status zurück.

### `getTrackBit()` / `setTrackBit(val)`
Liest/plant Gleisspannungsbit-Schaltung.

### `isr()`
Muss im externen ISR-Wrapper aufgerufen werden (`sxisr(){ sx.isr(); }`).

---

## 5) Interne Datenstrukturen und Zustände

### Zustandsautomat
- `SYNC` → Sync-Muster suchen
- `ADDR` → Basisadresse dekodieren
- `DATA` → 7 Datenframes je Basisadresse einlesen

### Relevante Zähler/Variablen
- `_zeroCount`: Sync-Erkennung
- `_adrCount`: Adressbit-Index
- `_dataFrameCount`: welches der 7 Datenbytes
- `_dataBitCount`: Bitposition im 12-Bit-Frame
- `_baseAdr`: dekodierte Basisadresse
- `_channel`: daraus abgeleiteter SX-Kanal (0..111)
- `_sx[112]`: Kanalpuffer

---

## 6) ISR-Ablauf (das Herz der Library)

In `isr()` wird zuerst geprüft, welche Flanke anliegt:

- **fallende Flanke (`SX_CLK` low):** `checkAndWrite()`
- **steigende Flanke (`SX_CLK` high):** Datenbit von `SX_DATA` lesen und je Zustand verarbeiten

Damit ist die Bibliothek ein kombiniertes Full-Cycle-System: schreiben (vorbereiten) und lesen (dekodieren) in einem präzisen Takt.

---

## 7) Read-Pfad im Detail (`switchAdr`, `switchData`)

### `switchAdr()`
- extrahiert TrackBit,
- setzt Bits B3..B0 für `_baseAdr`,
- wechselt danach in `DATA`.

### `switchData()`
- verarbeitet die 12 Bits eines Datenframes,
- ignoriert Trennbits,
- schreibt D0..D7 in `_data`,
- speichert am Ende `_data` nach `_sx[_channel]`,
- erhöht `_dataFrameCount`, und springt nach 7 Frames zurück auf `SYNC`.

---

## 8) Write-Pfad im Detail (`checkAndWrite`, `setSX_OUT`)

### `setSX_OUT(val)`
Abstraktion für Ausgangstreiber:
- `0` → aktiv 0 treiben
- `1` → aktiv 1 treiben
- `TRISTATE` → hochohmig/freigeben

### `checkAndWrite()`
- Im `ADDR`-Teil wird TrackBit gesetzt.
- Im `DATA`-Teil wird Kanal berechnet.
- Wenn `set()`-Auftrag aktiv ist und Kanal passt, werden nur geänderte Bits getrieben; gleiche Bits bleiben tri-state.

Warum das clever ist:
- weniger Busstörung,
- sauberes „Mitfahren“ auf einem geteilten Bus.

---

## 9) Warum der `_channel`-Fix in `switchData()` wichtig ist

In `checkAndWrite()` wurde `_channel` bereits korrekt aus `_baseAdr` und `_dataFrameCount` berechnet.

Aber `switchData()` nutzt `_channel` ebenfalls (Scope-Trigger + `_sx[_channel] = _data`). Wenn `_channel` dort nicht explizit neu gesetzt wird, kann ein alter Wert verwendet werden.

### Ergebnis ohne Fix
- Daten landen eventuell im falschen Kanalpuffer.
- Scope-Trigger kann falsche Frames markieren.

### Ergebnis mit Fix
In `switchData()` wird am Anfang identisch berechnet:

```cpp
_channel = (15-_baseAdr) + ((6-_dataFrameCount)<<4);
```

Damit sind Read- und Write-Pfad konsistent.

---

## 10) Praktischer Kontext aus den Beispielen

### 10.1 `examples/SxInterface/SxInterface.ino`
Lernzweck: „Bus-Monitor + Kommandoeingang“

- Gibt Kanaländerungen seriell aus (`V <ch> <data>`).
- Liest serielle Befehle (`S <ch> <data>`) und schreibt sie per `sx.set()`.
- Nutzt `attachInterrupt(0, sxisr, CHANGE)` korrekt.

**Takeaway:** Perfekt zum Testen/Verstehen der Kanalwerte und Write-Logik.

---

### 10.2 `examples/SX_Besetztmelder_V0310/SX_Besetztmelder_V0310.ino`
Lernzweck: „echtes Modul mit Persistenz und Programmierung“

- Liest 8 Eingänge und meldet Zustände über SX.
- Nutzt EEPROM für Moduladresse + Verzögerungsparameter.
- Implementiert Programmierroutine über definierte SX-Kanäle.
- Schaltet mit TrackBit-/Taster-Logik zwischen Betriebsarten.

**Takeaway:** Sehr gutes Muster für professionelle DIY-Rückmelder.

---

### 10.3 `examples/RT_Weiche_Signal/RT_Weiche_Signal.ino`
Lernzweck: „Aktorik (Signale/Weichen) + Programmiermodus“

- Dekodiert Bitfelder eines SX-Kanals zu Signalbildern/Weichenzuständen.
- Nutzt Klassenstruktur (`Signal`, `Turnouts`) für saubere Trennung.
- Speichert Decoderadresse im EEPROM.

**Takeaway:** Gute Blaupause für Funktions-/Zubehördecoder.

---

## 11) Typische Fehlerquellen + Debug-Strategien

1. **Falscher Interrupt-Mode**
   - Symptom: instabile oder fehlende Daten
   - Lösung: `CHANGE` statt `RISING`

2. **Falsches Basisboard-Setting**
   - Symptom: Schreiben funktioniert nicht oder fehlerhaft
   - Lösung: `_SXBASISBOARD_` korrekt auf 1 oder 2 setzen

3. **Zu viel Arbeit in ISR**
   - Symptom: Timing-Probleme
   - Lösung: ISR schlank halten, Logging in `loop()`

4. **Busy bei `set()` ignoriert**
   - Symptom: Schreibbefehle gehen verloren
   - Lösung: Rückgabewert prüfen / retry-Loop mit kurzer Wartezeit

5. **Unklare Kanalzuordnung**
   - Symptom: „falsche Adresse“ reagiert
   - Lösung: Kanalmapping-Formel und `_dataFrameCount` nachvollziehen

---

## 12) Roadmap für deine nächsten Projekte

### Phase A – Verstehen absichern
- SxInterface aufbauen, Kanaländerungen live beobachten.
- Mit Scope-Pin Triggerrahmen sichtbar machen.

### Phase B – Eigenes Modulgerüst
- Gemeinsame Basisdatei für:
  - Adressierung,
  - EEPROM-Parameter,
  - Programmierkanäle,
  - Diagnosemodus.

### Phase C – Erweiterung
- Kombi-Modul (Rückmeldung + Funktionsausgänge)
- Einheitliches Parametrierprotokoll über SX-Kanäle 1..5
- Versionierung im Modul ausgeben (HW/SW)

---

## Kurzfazit
Wenn du diese Doku einmal komplett durcharbeitest, hast du das nötige Fundament, um:

- die SX30-Library intern zu verstehen,
- robuste DIY-Decoder zu entwickeln,
- und bestehende openSX-Hardware sauber zu erweitern.

Wenn du willst, baue ich dir als nächsten Schritt ein **konkretes Projekt-Template** (Ordnerstruktur + Grundklassen + Beispiel-`ino`) für deinen nächsten Decoder.

---

## 13) Neues Ziel: Gleisbildstellpult (Basisboard 2.0) mit vielen SX-Adressen

Du willst bewusst **mehr als nur 1–2 SX-Adressen** in einem Gerät nutzen. Das ist möglich, wenn wir sauber strukturieren.

### 13.1 Anforderungen aus deiner Beschreibung
- Taster zum Weichenstellen.
- LEDs für Weichenlage.
- LEDs für Blockbelegung.
- LEDs für Signalbilder (zunächst Blocksignal rot/grün).
- Datenquellen können aus **unterschiedlichen SX-Kanälen** kommen.
- Möglichst viel auf **einer Hardware**, aber ohne Timing-/I/O-Probleme.

### 13.2 Was SX30 technisch zulässt
- Die Library puffert bis `MAX_CHANNEL_NUMBER = 112` Kanäle.
- Der Bus wird fortlaufend dekodiert; `get(ch)` liefert den zuletzt gesehenen Wert.
- Damit kannst du beliebig viele unterschiedliche SX-Kanäle „beobachten“, solange dein Anwendungscode effizient bleibt.

### 13.3 Der wichtigste Architekturtrick: Mapping-Tabelle
Statt „ein Kanal = ein Modul“, baust du eine **Zuordnungstabelle**:

- Eingang: `(sx_channel, bit)`
- Ziel: `Objekt im Stellpult` (Weiche, Block, Signal)
- Aktion: LED setzen, internen Zustand aktualisieren, Tasterlogik auslösen

So kannst du Weiche A aus Kanal 23, Block B aus 71 und Signal C aus 96 zusammen im selben Pult anzeigen.

### 13.4 Zyklusmodell (für stabilen Betrieb)
1. ISR läuft permanent (`sx.isr()`).
2. `loop()` liest nur „interessante“ Kanäle aus einer Liste.
3. Änderungen werden in einem Zustandsmodell gespeichert.
4. Ausgänge (LEDs) werden gebündelt aktualisiert (nicht einzeln mit vielen Delays).
5. Taster werden entprellt und in SX-Schaltbefehle übersetzt.

### 13.5 Realistische Grenzen auf ATmega328P
CPU-seitig ist das oft machbar, **I/O-seitig** ist es die Grenze:
- Viele LEDs + viele Taster übersteigen direkte Pins schnell.
- Basisboard 2.0 braucht bereits feste SX-Pins.

Daher ist eine Aufsatzplatine mit Erweiterungsbausteinen sinnvoll.

**Dein konkreter Hinweis ist sehr gut:** Wenn auf der Basisplatine die I2C-Leitungen bis zu den Aufsteckpins durchgereicht sind,
ist ein MCP23017 pro Aufsatz eine sehr gute Option.

- MCP23017 bringt 16 zusätzliche GPIOs pro Baustein.
- Mehrere Bausteine am selben I2C-Bus sind möglich (Adresspins).
- Ideal für Tastermatrix, LED-Zustandsanzeigen oder gemischte I/O-Gruppen.

Wichtig in der Planung:
- I2C-Pullups und Buslänge beachten.
- LED-Ströme ggf. mit Transistor-/Treiberstufe auslagern.
- Pollingrate so wählen, dass Bedienung reaktiv bleibt.

### 13.6 Aufsatzplatinen-Idee (empfohlen)
Für „viel Funktion auf wenig Platz“:

- LED-Ausgänge per Schieberegister/LED-Treiber (z. B. 74HC595 oder Treiber-ICs).
- Tastereingänge per IO-Expander oder Matrix.
- Bei verfügbarer I2C-Durchleitung: MCP23017 als standardisierte I/O-Erweiterung.
- Optional gruppierte Steckverbinder je Stellpult-Segment (Weichenfeld, Blockfeld, Signalfeld).

Vorteile:
- weniger Arduino-Pinbedarf,
- bessere Skalierung,
- übersichtliche Verdrahtung.

### 13.7 Geräteaufteilung: Wann 1 Gerät, wann mehrere?
**Ein Gerät**, wenn:
- mittlere I/O-Menge,
- kurze Reaktionswege,
- strukturierte, nicht-blockierende Software.

**Mehrere Geräte**, wenn:
- sehr große LED/Taster-Matrix,
- räumlich verteiltes Stellpult,
- Wartbarkeit wichtiger als absolute Hardware-Minimierung.

Pragmatisch: Start mit 1 Hauptgerät + optionaler Aufsatzlogik, dann bei Bedarf auf 2. Knoten teilen.

### 13.8 Software-Bausteine für dein Projekt (als nächster Implementierungsschritt)
- `mapping.h/.cpp`: Zuordnung SX-Bits ↔ Stellpultobjekte
- `panel_state.h/.cpp`: interne Soll/Ist-Zustände
- `inputs.h/.cpp`: Taster scan + Entprellung
- `outputs.h/.cpp`: LED-Ausgabe (direkt/erweitert)
- `sx_bus.h/.cpp`: Lesen/Schreiben über SX30 gekapselt

Damit bleibt das Projekt bei wachsender Größe beherrschbar.

### 13.9 Risiko-Liste (wichtig)
- Zu viele `delay()` im Hauptloop → träge Bedienung.
- Zu viele serielle Ausgaben → Timingstörungen in Echtbetrieb.
- Keine Entprellung → Doppelbefehle.
- Unklare Mapping-Dokumentation → spätere Inbetriebnahme schwierig.

### 13.10 Empfehlung für den Start
1. Erst eine kleine Referenzkonfiguration: 4 Weichen, 8 Blöcke, 4 Signale.
2. Mapping-Datei und LED-/Taster-Treiber sauber trennen.
3. Erst dann skalieren auf große Stellpultgröße.

So minimierst du Risiko und behältst die Kontrolle über Timing und Komplexität.


### 13.11 Verteilte Stellwerke statt „ein Mega-Stellpult"
Dein Ansatz ist praxisnah und technisch sehr sinnvoll:

- Nicht die komplette Anlage in ein einziges Pult pressen.
- Mehrere Stellwerke bauen und dort platzieren, wo sie betrieblich hingehören.
- Jeder Arduino verwaltet nur seinen lokalen Bereich.

Vorteile:
- weniger I/O pro Gerät,
- einfacher Verdrahtung und Fehlersuche,
- bessere Reaktionszeit und Wartbarkeit,
- kostengünstige Skalierung über wiederholte, gleiche Module.

**Beispielprofil (SBH):**
- 5 Weichen
- 6 Blöcke
- 5 Taster
- keine Signale

So ein Profil passt sehr gut zu einem kompakten Knoten (ggf. mit kleiner I/O-Erweiterung) und ist ein idealer Start für „Stellwerk V1“.

---

## 14) Parametrierung für viele SX-Adressen (ohne ständig neu zu flashen)

Dein Punkt ist zentral: Klassische SX-Programmierkanäle sind gut für kleine Decoder, aber unpraktisch für ein großes Stellpult mit vielen gemischten Ein-/Ausgängen.

### 14.1 Ziel
- **Ein Firmware-Image pro Stellwerk-Typ**,
- Konfiguration **am Gerät** ändern,
- ohne für jede Variante neuen Sketch zu schreiben.

### 14.2 Empfohlenes Konzept: „Konfigurierbarer Knoten"

Statt fester Logik im Code bekommt jedes Stellwerk:

1. **Objektliste** (z. B. 0..N-1):
   - Typ: `TURNOUT`, `BLOCK`, `SIGNAL_RG`, `BUTTON`
   - Quelle/Senke: SX-Kanal + Bit
   - Lokaler I/O-Pin oder Expander-Port
   - optionale Flags (invertiert, Blinkmodus, Verriegelung)

2. **Konfigurationsspeicher im EEPROM**
   - Header mit Versionsnummer + CRC
   - feste Maximalanzahl an Objekten
   - beim Booten laden und validieren

3. **Service-Modus am Gerät**
   - über Taste(n) + LED-Menü oder kleines Display
   - alternativ über USB-Serial-Menü
   - optional: Konfig-Datei per Tool an Gerät übertragen

So bleibt die Firmware gleich, nur die Konfiguration ändert sich.

### 14.3 Was ist besser als „für jedes Modul neu flashen"?

Praktisch bewährt ist ein 2-stufiger Ansatz:

- **Stufe A: Serien-Firmware** (gleich für alle Knoten eines Typs)
- **Stufe B: Vor-Ort-Konfiguration** (Adresse/Objekte/Zuordnung)

Das spart Zeit, reduziert Fehler und vereinfacht Wartung.

### 14.4 Konfigurationswege (praxisnah)

#### Option 1 – Taster + LED-Menü (ohne extra Hardware)
- + direkt am Gerät nutzbar
- – langsam bei vielen Parametern

#### Option 2 – USB-Serial CLI (empfohlen)
- + schnell, klar, skriptbar
- + kann „Profile“ importieren/exportieren
- – Laptop nötig

#### Option 3 – kleines I2C-Display + Encoder/Taster
- + komfortabel im Feld
- – mehr Hardwareaufwand

Für den Start ist **Option 2 (Serial-CLI)** meist das beste Verhältnis aus Aufwand/Nutzen.

### 14.5 Sinnvolle harte Grenzen (wichtig für Stabilität)

Du hast recht: Wir sollten Limits definieren.

Beispiel für einen „Stellwerk-Knoten V1“:
- max. **16 Objekte** insgesamt
- davon max. 8 Weichen, 8 Blöcke, 4 Signale RG, 16 Taster (je nach I/O-Budget)
- max. **16 verschiedene SX-Kanäle** pro Knoten
- max. 1 Profil im EEPROM (optional 2 mit Fallback)

Warum Limits gut sind:
- deterministische Laufzeit,
- weniger Konfigurationsfehler,
- klarer Hardware-BOM.

### 14.6 Datenmodell-Vorschlag (EEPROM)

- `config_version`
- `node_id`
- `object_count`
- `objects[ MAX_OBJECTS ]`
  - `object_type`
  - `sx_channel`
  - `sx_bit`
  - `io_bank`
  - `io_index`
  - `flags`
- `crc16`

Wenn CRC/Version ungültig → Default-Profil laden + Service-Mode aktivieren.

### 14.7 Betriebsmodell für mehrere Stellwerke

Das passt perfekt zu deinem Ansatz:
- pro Standort ein lokaler Knoten,
- jeder Knoten hat überschaubare Objektzahl,
- Konfiguration lokal im Gerät gespeichert,
- gleiche Firmwarebasis für alle Knoten desselben Typs.

**Beispiel SBH-Knoten (dein Fall):**
- 5 Weichen
- 6 Blöcke
- 5 Taster
- 0 Signale

Das liegt klar innerhalb eines sinnvollen V1-Limits und ist damit robust umsetzbar.

### 14.8 Konkrete nächste Umsetzungsschritte

1. `MAX_OBJECTS` und `MAX_SX_CHANNELS_PER_NODE` final festlegen.
2. `struct Config` definieren (inkl. CRC).
3. Serial-CLI Kommandos festlegen (`list`, `set`, `save`, `load`, `factoryreset`).
4. Service-Mode Bootlogik implementieren.
5. Erst SBH-Profil aufspielen und testen, dann auf weitere Stellwerke klonen.

Damit bekommst du ein professionelles, wartbares System – ohne ständiges Firmware-Neuschreiben.
