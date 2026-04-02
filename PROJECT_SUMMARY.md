# Projektzusammenfassung (aktueller Stand)

## Zielbild
Neues Ziel ist ein **Gleisbildstellpult** auf Basis der openSX SX30 Library und Basisboard 2.0:
- Weichen stellen (Taster)
- Weichenlage anzeigen (LED)
- Blockbelegung anzeigen (LED)
- Signalstellung anzeigen (zunächst rot/grün)

Dabei dürfen die Daten aus **vielen unterschiedlichen SX-Kanälen** stammen (nicht nur 1–2 Adressen wie in bisherigen Beispielen).

## Was dokumentiert wurde
1. Ausführliche SX30- und Arduino-Hintergrunddoku (ISR, API, Zustandsautomat, Read/Write-Pfade).
2. Erklärung des `_channel`-Fixes in `switchData()`.
3. Stellpult-Konzept:
   - Multi-Adress-Mapping über Zuordnungstabellen,
   - I2C-Erweiterungsweg über MCP23017,
   - verteilte Stellwerke statt ein einziges Großpult.
4. Parametrierkonzept für viele Adressen ohne ständiges Neu-Flashen:
   - einheitliche Firmware + lokale Konfiguration im EEPROM,
   - Service-Modus am Gerät (bevorzugt Serial-CLI),
   - harte Limits pro Knoten (Objekte, SX-Kanäle) für Stabilität.

## Technischer Kernpunkt
- SX30 kann viele Kanäle beobachten; die Herausforderung liegt primär in I/O-Expansion und sauberer Softwarearchitektur.
- Deshalb ist eine Mapping-zentrierte, konfigurierbare Knotenarchitektur der empfohlene Weg.

## Konkretes Betriebsmodell
- Verteilte Stellwerke statt ein einziges Großpult.
- Jeder Arduino verwaltet nur lokale Objekte.
- Beispiel SBH-Knoten: 5 Weichen, 6 Blöcke, 5 Taster, keine Signale.

## Nächster Schritt
- „Stellwerk V1“ konkretisieren:
  - `MAX_OBJECTS` und `MAX_SX_CHANNELS_PER_NODE`,
  - EEPROM-Configstruktur + CRC,
  - Serial-CLI-Befehle (`list`, `set`, `save`, `load`, `factoryreset`),
  - erstes SBH-Profil erstellen und testen.
