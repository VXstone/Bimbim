# Bimbim 🔔

Wie weit kommst du in 24 Stunden mit dem Schweizer öV?  
Starthaltestelle, Startzeit und Verkehrsmittel wählen, Abfahrt aussuchen, Ausstieg wählen – Ziel: möglichst weit weg (Luftlinie) vom Startpunkt kommen.

**Live spielen:** https://vxstone.github.io/Bimbim/

## Features

- **Echte Schweizer Fahrplandaten:** Abfahrten, Gleis-/Kantenangaben und Zwischenhalte direkt über `transport.opendata.ch` (opentransportdata.swiss).
- **Getrennte Verkehrsmittel-Filter:** Frei kombinierbar – **Zug Fernverkehr (EC/IC/IR)**, **Zug Regionalverkehr (RE/R/S/…)**, **Tram**, **Bus**, **Schiff** und **Seilbahn**.
- **Fahrzeug-Animationen & Operator-Farbprofile:** Dynamische Fahrzeug-SVGs (Schnellzug, Regionalzug, PostAuto/Bus, Tram, Schiff, Seilbahn) im Farbprofil von 18 Schweizer Verkehrsbetrieben (SBB, BLS, PostAuto, RhB, SOB, VBZ, BVB, BLT, Bernmobil, RBS, TPG, tl, vbl, Thurbo, zb, MGB, STI, VBG) – inklusive **Fahrzeug-Bibliothek** im Footer.
- **Zu Fuss wechseln (WASD & Schnellwechsel):**
  - **Direkt-Umstieg:** Die 3–4 nächstgelegenen Haltestellen im Umkreis von 500 m erscheinen direkt als Buttons neben *„Zu Fuss“* (unter 50 m ohne Zeitverlust, 50–120 m mit 1 Minute, darüber realistische Gehzeit).
  - **Freies Laufen:** Mit **WASD**, **Pfeiltasten** oder dem **On-Screen-Steuerkreuz** frei über die swisstopo-Karte laufen und jede Haltestelle im **100-m-Radius** anklicken.
- **Fahrtenbuch & Export:** Farbcodierte Routenlinie auf der swisstopo-Karte, Rückgängig-Funktion, automatisches Speichern im Browser (`localStorage`) und kopierbare Resultat-Zusammenfassung.
- **Responsives Layout:** Auf breiten Bildschirmen stehen Karte und Abfahrtstafel nebeneinander, mobil sauber untereinander.

## Lokal starten

Das gesamte Spiel besteht aus einer einzigen `index.html` ohne Build-Schritt – einfach im Browser öffnen oder über GitHub Pages ausliefern.

## Credits & Datenquellen

- **Fahrplandaten:** [transport.opendata.ch](https://transport.opendata.ch) (opentransportdata.swiss)
- **Kartenmaterial:** © [swisstopo](https://www.swisstopo.admin.ch/) · Darstellung mit [Leaflet](https://leafletjs.com/)
- **Inspiration:** [Ding Ding](https://edjefferson.com/dingding/) von Ed Jefferson
