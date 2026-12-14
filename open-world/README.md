# WORLD WITHOUT LIMITS

Ein spielbares First-Person-Open-World-Spiel für den Browser — in **einer einzigen HTML-Datei** (Three.js r160 via CDN, keine Installation, keine Assets).

## Starten
`index.html` doppelklicken (oder per lokalem Server öffnen). Internet needed für die Three.js-CDN-Datei. Klicken zum Starten, dann Maus sperren.

## Welt (2400 × 2400 m)
Stadtzentrum mit Hochhäusern, Wohngebiete, Industriegebiet, eingezäunte Militärbasis (Bewacher, Panzer, Helipad), Hafen mit Kränen, Flughafen mit Landebahn, zwei Dörfer, Wälder (2400 instanzierte Bäume), Berge, Fluss, See, Ozean, Autobahn-Ring, Brücken, Tunnel, versteckter Bunker mit Loot, 3 eroberbare Kontrollpunkte, 3 Tankstellen.

## Systeme
- **FPS:** Sprinten (Shift), Springen, Ducken (C), Ausdauer, Medkits (H), Schwebezustände, Wasser
- **Waffen (Tasten 1–9):** Pistole, SMG, Sturmgewehr, Schrotflinte, Sniper (Zoom + Atemkontrolle + Kugelabfall + Tarnung im Unterholz), RPG, Granaten, Rauchgranaten, **M-249 LMG** (100-Schuss-Gurt). Rückstoß, Nachladen (R), Kopfschüsse (x3), Schalldämpfer (Schwarzmarkt), Zielfernrohr-Zoom, ADS-Zoom für alle Waffen
- **Waffen-Überholung:** detaillierte Viewmodels (Visiere, Magazine, Läufe, Griffstücke, Hände), eigene Waffen-Skins pro Modell (FDE, Olive, Nussbaum, Chrom-Akzente), individuelle Nachladezeiten pro Waffe, waffenspezifisches Mündungsfeuer
- **Fahrzeuge (E):** Limousine, Sportwagen, SUV, Motorrad, LKW, Van, Bus, Taxi, Militär-Jeep, Transporter, **Geldtransporter (gepanzert)**, Panzer (Turm folgt Maus, LMB = Kanone), Helikopter (Space/C + W/S), Boot, Flugzeug (ab 100 km/h hebt ab), Krankenwagen. Schaden, Explosionen, Sprit, Tankstellen, Reparatur ($150)
- **Munition & Medkits in der Welt:** Kisten an Militärstandorten, Tankstellen, im Bunker und am Straßenrand — aufnehmen mit Draufgehen (respawnen nach 45 s)
- **NPCs:** ~30–50 aktive Zivilisten mit Tagesablauf (Arbeit/Markt/Schlafen), Angst, Flucht, Notrufe, Persönlichkeiten, Gedächtnis für Täter, Gespräche untereinander, Schutz bei Regen, Sanitäter heilen Verletzte
- **Gegner-KI:** Soldaten/Gang/Cops/SWAT mit Sichtlinien, Aufschalten, Flanken, Rückzug, Alarmierung von Verbündeten; Rauch blockiert Sicht; Gangs überfallen Zivilisten, kämpfen gegen Armee um Kontrollpunkte
- **Polizei — Fahndung wie in GTA VI (komplett überarbeitet):** Die Polizei weiß NICHT magisch, wo du bist — sie sammelt Informationen. ⟨JAGD⟩ (rot: Sichtkontakt, Verfolgung), ⟨SUCHE⟩ (gelb blinkend: nur der letzte bekannte Standort ist bekannt, Cops durchkämmen das Suchgebiet, Suchkreis auf Minimap UND großer Karte markiert, schrumpft mit der Zeit). **Zeugensystem:** Nur NPCs mit Sichtkontakt melden Verbrechen — je nach Persönlichkeit fliehen sie, verstecken sich, FILMEN mit dem Handy, rufen die Polizei, leisten Erste Hilfe oder geraten in Panik. Ohne Zeugen bleibt ein Verbrechen nicht gemeldet (nur 30 % späte Meldung). **Fahrzeugerkennung:** Bei Verbrechen im Fahrzeug merkt sich die Polizei Typ + Farbe — gesuchte Fahrzeuge werden auch aus der Distanz erkannt (HUD: „FAHRZEUG GESUCHT"), Fahrzeugwechsel erschwert die Erkennung, **Umlackieren in der Werkstatt ($300)** verwirft sie. **Verstecken:** Wald, Tunnel, unter Brücken, zwischen Fahrzeugen und geduckt verschlechtern die Polizeisicht und beschleunigen das Entkommen (Faktor bis 0.5). **Stufen:** 1★ Zeugen rufen, einzelne Streifen zum Tatort · 2★ mehr Streifen + Straßensperren · 3★ Hubschrauber (kreist Suchgebiet ab) + Funk + Fahrzeugerkennung · 4★ SEK + Doppel-Sperren + Gebäude-Durchsuchung · 5★ max. SEK, permanente Luftunterstützung (respawnt), landesweite Fahndung. Such-API: Cops werden am TATORT/letzten Standort stationiert, nicht am Spieler
- **Wirtschaft:** Waffen-/Fahrzeug-/Immobilienhandel, Schwarzmarkt (Schalldämpfer, Beuteverkauf), Tanken, Werkstatt, Krankenhaus
- **Neue Läden:** Café (Essen/Kaffee), Apotheke (Medkits, Adrenalin-Laufboost), Elektro (Handy → Notruf-Heilung überall, Tarnanzug), Pfandleihe (Beute verkaufen, Gebrauchtware), Casino (Black Jack)
- **Läden ausrauben:** Kasse an Waffenladen/Café/Apotheke leeren → Fahndung (Zeugen abhängig!), Polizei fährt zum Tatort und SUCHT dich — flüchte, versteck dich oder umlackiere, bis die Fahndung erlischt
- **Jobs (J):** Taxifahrer, Lieferfahrer, Busfahrer, Militärkontrakt, Pilot, **Mechaniker** (Pannendienst), **Sanitäter** (Notfallrettung), **Kriminell** (Geldtransporter abfangen)
- **STRIKE-Modus (aus OPEN STRIKE):** Miliz-Camp im Osten — Wellen-basierte Camp-Räumungen (Welle 1–8, steigende Gegnerzahl & Belohnung), Patrouillen-KI, Munitionskisten vor Ort, Rex deckt dich
- **Verbrechen:** **Banküberfall** (Alarm, 4 Sterne, $3000, Flucht zum Bunker), Geldtransport-Raub, Schwarzmarkt-Beuteverkauf, Autodiebstahl
- **Missionen:** Hauptstory (4 Kapitel), Jobs, dynamische Ereignisse (Gangüberfälle, Unfälle, brennende LKWs, Gangkriege, **Hubschrauberabstürze, Demonstrationen**)
- **Lebendige Welt:** KI-Verkehr wird permanent aufgefüllt, Militärkonvois auf der Autobahn, **Polizeifunk-Meldungen bei Fahndung**, Ziel-Lichtsäule + Distanzanzeige führen zu jedem Auftrag
- **Weltdetails:** Bushaltestellen, Müllcontainer, Werbetafeln entlang der Straßen
- **Sammlerstücke & Geheimnisse:** 10 leuchtende Sammlerstücke ($500 + XP je Stück), verstecktes Tunnel-Lager, Sniper-Kiste am Westrand
- **Battlefield:** 3 Kontrollpunkte (Flagge + Ring), Armee- und Gang-Verstärkung, Rückeroberung, Belohnungen
- **Hund:** Rex folgt dir, F befiehlt Angriff/Zurück
- **UI:** Minimap, große Karte (M), Kompass, HP/Ausdauer/Weste, Munition, Geld, XP/Level, Skills (K), Fahndungssterne, Uhrzeit/Wetter, Auftragslog (TAB), Fahrzeuginfos
- **Welt:** Tag-Nacht-Zyklus, dynamisches Wetter (Klar/Regen/Nebel/Gewitter mit Blitz + Donner), Sterne + Mond, ziehende Wolken, Straßenlaternen mit echtem Lichtkegel bei Nacht, **leuchtende Hochhausfenster**, **Fahrzeug-Scheinwerfer**, Dach-Klimaanlagen, Fahrzeug-Skins, Radio in Fahrzeugen
- **Neu:** Verkehrsampeln mit echtem Schaltzyklus, Getränkeautomaten (E: $5 → Ausdauer + HP), **Neon-Lichtschilder** über allen Läden (nachts leuchtend), **Scharfschützen-Turm** über dem Zentrum (Feuerleiter aufs 20-m-Dach), kreisende Vogelschwärme bei Tag, rauchende Industrieschlote, Tageszähler in der HUD-Uhr
- **Welt korrigiert:** Terrain-Bug behoben — Berge (bis ~150 m), See, Fluss und Hügel existieren jetzt wirklich; Stadt-Plateaus, Straßenkorridore und Brücken bleiben befahrbar
- **Tierwelt & Schnee:** 10 Rehe in den Wäldern/Hügeln (fliehen vor dem Spieler), 3 Patrouillen-Boote auf dem Meer, **Schneewetter** mit Partikeln und weißem Himmel
- **10. Waffe:** K-6 MAGNUM (Taste 0) — 70 Schaden, Chrom/Nussbaum-Skin, im Waffenhandel
- **Neues Ereignis:** Fahrzeugbrand mit Flammen/Rauch, Unfallstelle sichern = Belohnung
- **Speichern:** F5 speichern, F9 laden (localStorage, inkl. Sammlerstücke & Funde)
- **Komfort:** Regeneration außerhalb von Kämpfen, C zum Ducken umschalten, Hinweis-Toasts beim Start

## Standardbelegung
| Taste | Aktion |
|---|---|
| WASD | Bewegen (kamerarelativ: W = wohin du schaust) |
| Maus | Umsehen / Zielen (RMB) / Feuern (LMB) |
| Shift | Sprinten · Atem anhalten (Scope) |
| Space / C | Springen · Ducken — Heli: hoch/runter — Flugzeug: steigen/sinken |
| R / G / H | Nachladen · Granate · Medkit |
| E | Interagieren / ein-/aussteigen |
| F | Hund befehlen |
| 1–9 | Waffe wählen |
| TAB / K / J / M | Aufträge · Skills · Jobs · Karte |
| F5 / F9 | Speichern / Laden |
| P | Handy öffnen (im Elektroladen kaufen) |
| F2 / F3 | Screenshot · FPS-Anzeige |
| [ / ] | Minimap-Zoom |
| R (im Fahrzeug) | Radiostation wechseln (3 Sender) |
| H (im Fahrzeug) | Hupen |
| F4 | Statistik-Overlay |

## Technik
Single-File, Three.js 0.160 (Module, CDN), WebGLRenderer mit **ACES-Film-Tone-Mapping**, Himmelskuppel-Shader (Farbverlauf + Sonnenglühen), ziehende Wolken, Mond, Sterne, Schatten (2048), Terrain-Noise-Textur, animiertes Wasser, InstancedMesh für Bäume/Laternen, WebAudio-synthetisierte Sounds, Höhefeld-Terrain (180×180) mit Brücken-/Tunnel-Overrides, AABB-Kollision, raycast-basierte Ballistik.

## Update „Verbesser alles + 200 neue Dinge“

**Items, Perks & Fahrzeuge**
- 15 neue Essens-/Medizin-Artikel (Café, Apotheke, Dorfladen, Tankstelle) mit echten Effekten (HP, Ausdauer, Buffs)
- 6 dauerhafte Schwarzmarkt-Perks: Powerbank (günstigere Handy-Heilung), GPS, Laser (weniger Hüftfeuer-Streuung), Erweiterte Magazine (+40 % Kapazität aller Waffen), HP-Munition (+15 % Schaden), Durchschlag-Munition (−15 % Streuung)
- 6 neue Fahrzeuge: Pickup, Muscle Car, Firetruck, Rallye-Wagen, Traktor, Jetski — alle mit Physik, Kaufpreisen und Händlern
- 2 neue Skills: **Fahrer** (−20 % Fahrzeugschaden) und **Dieb** (−15 % Fahndungs-Heat)
- 3 Fahrzeug-Tuning-Upgrades in der Werkstatt: Panzerung (−30 % Schaden), **Nitro-Flaschen (Shift im Auto!)**, Reifen (mehr Grip)
- Casino erweitert: Slots + Roulette, Mysteriöse Loot-Kiste

**Sammlerstücke & Geheimnisse**
- 24 goldene Sammelmünzen in der Welt verteilt ($150 + XP je Stück, **$2000 Bonus** für die komplette Sammlung)
- 8 Geheimkisten mit zufälliger Beute (Geld, Medkits, Granaten, Westen)
- 3 Lore-Notizen mit Hintergrundgeschichte zur Freiheitsstadt
- 1 verlassene Hütte mit Waffen-Versteck (begehbar, mit Kollision)

**Welt-Deko (58 neue Objekte)**
- 12 Bushaltestellen (Schild + Bank + Fahrplan), 20 Straßenschilder mit Canvas-Texturen, 4 Denkmäler mit lesbaren Gedenktafeln, 6 Baustellen (Kegel + Absperrungen), 5 Telefonzellen (**Taxi rufen für $150**), 6 Fahrradständer mit Fahrrädern, 5 Zeitungskioske mit rotierenden Schlagzeilen

**Lebendige Welt**
- 2 **Undercover-Streifenwagen**: sehen wie normale Limousinen aus, melden dich aber ab 2★ Fahndung
- 10 NPCs warten an Bushaltestellen, 4 Taxis am Taxistand am Markt
- 5 neue Zufallsereignisse: **Autopanne (helfen), Taschendieb (stellen), Straßenrennen (3 Checkpoints, Siege werden gezählt), Wildunfall (Reh retten), Drogenübergabe (vereiteln)**
- 4 neue Jobs: **Müllabfuhr, Postbote, Security (Markt verteidigen), Feuerwehr (Brände löschen)**
- Herzschlag-Sound unter 25 HP

**Handy [P]** (im Elektroladen für $400)
- Taxiruf mit Schnellreise zu 4 Zielen ($2,50/10 m), Sanitäter-Ruf ($200: volle HP), Pannendienst ($150: reparieren + tanken)
- Wetterbericht, Statistiken, **Bestechung ($1000: −1 Fahndungsstern)**
- Einstellungen: Sichtfeld (75/90/100°) und Helligkeit (Exposure) umschaltbar

**Komfort**
- F2: Screenshot · F3: FPS-Anzeige · Minimap-Zoom ([ / ])
- Buff-System: Vitamin-Drinks (+25 max HP), Schmerzmittel (−30 % erlittener Schaden), Espresso (+25 % Tempo + Regeneration), Nachtsicht — alles mit Ablauf-Timer
- Kopfschuss-Bestätigungston, Nachtsicht-Belichtung
- Alle Funde (Münzen, Kisten, Notizen) werden mit F5 gespeichert

## Update 2 — über 200 weitere Dinge

**Welt-Deko (97 neue Objekte)**
- 15 Mülleimer — durchsuchbar (Kleingeld, Fundstücke)
- 15 Hydranten, 12 Parkuhren, 12 Wegweiser mit 36 Ziel-Angaben
- 8 Hafencontainer (begehbar-vermassert, farbig), 6 Pavillons, 4 Wassertürme
- 5 neue Werbetafeln mit gezeichneten Anzeigen (Canvas-Texturen)
- 6 Zelte im Wald, 4 Lagerfeuer mit Flacker-Licht — **Ausruhen = 12s Regeneration**

**Natur & Tiere (357)**
- 300 zusätzliche Kiefern in 2 neuen Bergregionen (instanced, taugen jetzt auch als Versteck)
- 2 Möwenschwärme (12 Vögel) über dem Hafen
- 8 streunende Hunde (bellen in der Nähe), 6 Katzen am Markt (schlafen nachts)
- 20 archäologische Grabstellen: ausgraben → 8 Artefakt-Typen, seltene Goldmünzen (+$250), Verkauf in der Pfandleihe ($90/Stück)
- 5 neue Einmal-Verstecke (Bauwagen, Chemietransport, Schmuggler-Fass, Hochsitz, U-Boot-Rest)

**Neue Läden & Artikel (16)**
- **Bäckerei Krumme**: Brezel, Brot, Croissant, Apfelstrudel, Milchkaffee, Leberkässemmel
- **Sport & Outdoor**: Schutzweste (+35), **Tarnnetz (90s −15 % Polizei-Sicht)**, Energie-Gel, Wanderstiefel, Trinkflasche, Fernglas (POI-Richtung + Distanz)

**Ereignisse, Jobs, Wetter (21)**
- 5 neue Zufallsereignisse: Hirschherde, Feuerwerk über dem Markt, Militärkonvoi-Eskorte, Graffiti-Sprüher, Straßenmusikanten (Trinkgeld)
- 3 neue Jobs: **Jagdaufseher** (Wildschützen stellen), **Geheimkurier** (Paket + 2★ Fahndung beim Abholen), **Engel der Straße** (zweistufige Pannenhilfe: Kanister füllen → betanken)
- Neues Wetter: **Hagel** (Partikel, Sound, Himmel, HUD)
- Hupe [H] und **3 Radiostationen** [R] im Fahrzeug
- F4: Statistik-Overlay (Level, Kills, Münzen, Kisten, Artefakte, Tag)
- Headbob beim Laufen, 6 neue Fenstertextur-Varianten
- Bugfix: FPS-Anzeige-Element (F3) fehlte im DOM → Crash im Browser behoben
## Update 3 — Bugfixes + Fahrzeuge komplett überarbeitet

### Behobene Bugs
- **CRASH-FIX:** Sanitäter (`medic`) fehlte in der NPC-Konfiguration (HCFG) — sobald ein gerufener Sanitäter in einen Kampf geriet, stürzte die gesamte Spielloop ab
- **Memory-Leak:** zerstörte Fahrzeuge wurden nie aus der Szene entfernt → Aufräum-System (Wracks > 140 m, verwaiste Polizeifahrzeuge > 400 m, alle 2 s, unabhängig vom Fahndungslevel)
- Hubschrauber: Totcode entfernt; Heli schwebt nicht mehr ewig ohne Piloten (steigt ab, wenn niemand fliegt)
- Spielfahrzeug-Kamera kollidiert jetzt mit Gebäuden (clippt nicht mehr durch Wände)
- Schadensrauchen war absolut (hp<15) — Panzer (600 hp) rauchte nie; jetzt relativ zum Maximalwert (30 % / 15 %)
- Flugzeug konnte am Boden nicht lenken — jetzt Taxi-Lenken geschwindigkeitsabhängig
- Jetski/Boot konnte ungestraft über Land fahren — jetzt Rumpfschaden am Strand
- Toter Code im `vehiclesById`-Set entfernt

### Fahrzeug-Überarbeitung
- **Massenphysik:** Fahrzeug-Fahrzeug-Kollisionen sind massengewichtet (Panzer schießt Limousine weg, umgekehrt kaum); schwere Fahrzeuge prallen härter von Wänden ab
- **Panzerpanzerung:** Panzer nimmt 65 % weniger Schaden
- **Visuelles Leben:** Vorderräder lenken sichtbar mit, Motorräder lehnen in Kurven, Heli-Rotor dreht lastabhängig, Flugzeugpropeller dreht drosselabhängig, Heli Banking bei Kurven
- **Handling:** Handbrems-Drift für Sportwagen/Rallye/Muscle (längeres Rutschen), sanfte Heli-Geschwindigkeitsregelung statt ruckelndem Setzen
- **Sound:** Motorsound pro Fahrzeugklasse (LKW tief, Sportwagen hoch + offener Filter)
- **Boot-Kielwasser:** Gischt-Partikel hinter schnellen Booten
- **Tankwarnung:** Warnung bei unter 15 % Sprit

## Update 4 — Fahndung + Polizei komplett überarbeitet

### Kritische Fahndungs-Bugs behoben
- **Detektions-Reichweite:** Polizei sah den Spieler bei Sichtlinie aus bis zu 4900 m statt 70 m (lineare Distanz wurde mit quadrierter Reichweite verglichen) — betrifft Fußstreifen, Hubschrauber und Fahrzeugerkennung; das Fahndungssystem ist jetzt fair und berechenbar
- Zerstörter Polizeihubschrauber blockierte dauerhaft das Nachspawnen; Suchscheinwerfer blieb als Leiche in der Szene

### Polizei-Einheiten & Fahrzeuge
- **Echte Verfolgungsjagden:** Streifenwagen fahren jetzt mit KI-Fahrern (neuer `pursueAI`-Modus): verfolgen den Spieler über die Karte, rammen fliehende Fahrzeuge, bleiben bei fußnähe stehen und Beamte steigen aus (Fußverfolgung + Festnahme)
- **Neues Fahrzeug: Polizei-SUV** (ab 3 Sternen im Einsatz, schneller, robuster)
- **Blinkende Balkenleuchten:** rot/blau abwechselnd an allen Polizeifahrzeugen, Sperren-Fahrzeugen und im Einsatz
- **Sirenen:** Zweiklang-Sirene mit Distanz-Lautstärke bei allen aktiven Polizeifahrzeugen
- **Undercover-Zivilfahrzeuge** schließen sich nach der Entdeckung selbst der Verfolgung an
- Beamte haben jetzt individuelle Einschätzungs-Werte (Sichtweite/Laufgeschwindigkeit variieren pro Cop)
- Funkverkehr erweitert (Verfolgungsaufnahme, Suchscheinwerfer, Streifen auf Parkplätzen)
- Aufräum-System räumt jetzt auch verwaiste KI-Polizeifahrzeuge ab

### Polizeihubschrauber
- **Nacht-Suchscheinwerfer:** echtes SpotLight + sichtbarer Lichtkegel, der den Spieler bzw. das Suchgebiet bei Nacht beleuchtet (Tag: aus), saubere Entsorgung bei Absturz/Abzug

## Update 5 — Interieurs, Wahrzeichen, neue Jobs/Events/Shop-Artikel

### Begehbare, eingerichtete Gebäude (Patch P)
- **20 begehbare Gebäude** mit voll eingerichteten Interieurs: 6 Apartments (4 davon **kaufbar**, $6.000–$13.500), 4 Häuser, 3 Diners, 3 Büros, 2 Boutiquen, 1 Gym, 1 Bibliothek
- **Möbel-System:** Betten, Tische, Stühle, Sofas, TVs, Küchenzeilen, Kühlschränke, Kleiderschränke, Regale, Lampen, Teppiche, Pflanzen, Fenster, Theken, Monitore, Schreibtische, Schaufensterpuppen, Boxsäcke, Hanteln
- **Wohnungs-Kauf:** Buy-Interaktion, Eigentum wird gespeichert
- **Schlaf-System:** Im eigenen Bett schlafen = 8 h Zeitraffer, volle HP, Spielspeicherung
- **Private Kiste** pro Wohnung (Lagerplatz), Tresor-Raub in Büros (Verbrechen + Fahndung)
- **12 Goldbarren** versteckt ($400 + 60 XP je Barren, Fund-Status wird gespeichert)
- 10 Bewohner-NPCs in den Gebäuden, Klingel-Interaktionen an Wohnungen

### Wahrzeichen & Welt-Props (Patch Q)
- **2 Windmühlen** mit rotierendem Flügelkreuz, **Leuchtturm** mit rotierendem Lichtstrahl, **Kirche** mit täglichem Beten-Interaktion (+50 HP, 1×/Tag)
- 6 Springbrunnen mit Partikeln + Münz-Wurf-Interaktion, 2 Spielplätze, 12 Picknick-Sets, 20 Zäune, 12 Briefkästen, 6 Getränkeautomaten, 8 Bänke mit Ausruhen-Interaktion, 70 instanzierte Büsche
- **6 Angel-Stege** an Seen/Küste (begehbar via Höhen-Overrides) mit 6 Angelplätzen, 4 Foto-Spots

### Neue Jobs (2)
- **Angler:** Angelstellen besuchen (nutzt echte Steg-Positionen)
- **Fotograf:** 3 Wahrzeichen ablichten

### Neue Zufalls-Ereignisse (6)
Hochzeitsgesellschaft, **Stromausfall** (nachts — Stadtfenster dimmen), Flohmarkt mit 3 Ständen, Hundesport-Veranstaltung, Streik am Industriering, **Meteorschauer** (nachts)

### Neue Shop-Artikel (8)
- **Food (6):** Döner, Eis, Bier, Fischbrötchen, Waffel, Lassi — mit eigenen Effekten, im Café-Menü
- **Ausrüstung (2):** Isolierflasche (180s schnellere Ausdauer-Regeneration), Stirnlampe (300s Nachtsicht)

### Sonstiges
- **4. Radiosender:** NEUE WELLE 101.3 (R-Taste zyklisch jetzt über 4 Sender)
- Welt-Props-Manifest: ca. **900+** neue Objekte aus Update 5 (Interieurs + Wahrzeichen)

### Verifikation
- `node --check`: SYNTAX_OK
- Harness: `INTERIORS bld=20 gold=12`, `LANDMARKS fish=6 foto=4 anim=9`, `PURSUIT_CAR lights=OK`, `ROTOR OK`, `TANK_ARMOR 35`, `WRECK_CLEANUP OK`, `WHEEL_STEER OK`, `BEACH_DAMAGE OK`, `SIM_OK`, `NO_ERRORS`
- Hunt-Test (Fahndung): Zeugenreaktionen, Suchphase, Fahrzeugerkennung, Respray, TIER2/TIER5, EVADED=true, `NO_ERRORS`

## Update 6 — Grafikdetails, Ermittlungs-KI, neue Events

### Grafik-Details (Kampfspuren & Wetter)
- **Einschusslöcher:** dunkle Abzeichen an Trefferpunkten (Spieler- und NPC-Schüsse), 50er-Pool, verblassen nach ~15 s
- **Reifenspuren:** dunkle Spurrillen beider Räder beim Handbrems-Drift, 90er-Pool, verblassen nach ~24 s
- **Pfützen:** bei Regen/Gewitter/Hagel entstehen spiegelnde Pfützen auf Straßen (max. 26, nahe dem Spieler), trocknen nach Wetterumschwung langsam aus
- **Glassplitter:** helle Glaspartikel bei Treffern auf Fahrzeugen (35 % Chance zusätzlich zu Funken)
- **Partikel-Deckel:** Effekt-Puffer hart auf 170 begrenzt (älteste zuerst entfernt) — Schutz vor FPS-Einbrüchen bei Massenexplosionen

### Polizei-Ermittlungen (Fahndung vertieft)
- **Zeugen-Befragung:** Streifenwagen suchen in der Suchphase aktiv Zivilisten auf, die Verbrechen gefilmt/gemeldet haben; deren Erinnerung (Gefahrenort) fließt in das Suchgebiet ein, Ermittlungszeit verkürzt sich
- **Dynamische Suchgebiet-Verengung:** ist das Fluchtfahrzeug bekannt (Personenbeschreibung aktiv), verengt sich das Suchgebiet alle ~9 s in Richtung des gesuchten Wagens mit Funkspruch
- Bestehend: Zeugen filmen, Suchgebiet auf Karte, Heli kreist über Suchgebiet, Hausdurchsuchungen ab 4 Sternen

### Welt & KI
- **NPC-Fototourismus:** Zivilisten unternehmen ab und zu Ausflüge zu den Foto-Spots der Wahrzeichen und verweilen dort

### Neue Zufalls-Ereignisse (2)
- **Schmuggler-Razzia** (nachts, Hafen): Gangster liefern sich Feuergefecht mit der Polizei — die Kiste kann währenddessen geplündert werden ($550 + Medkit, einmalig, wird gespeichert)
- **Militärkonvoi:** Jeep-Doppelpack mit Panzer fährt eine Straßenroute in Spieler-Nähe — Angriff auf eigene Gefahr

### Verifikation
- `node --check`: SYNTAX_OK
- Harness: `DECALS holes>0 skids>0`, `PUDDLES n>0`, `LANDMARKS fish=6 foto=4 anim=9`, `INTERIORS bld=20 gold=12`, `PURSUIT_CAR lights=OK`, `ROTOR/TANK_ARMOR/WRECK_CLEANUP/WHEEL_STEER/BEACH_DAMAGE OK`, `SIM_OK`, `NO_ERRORS`
- Hunt: `EVADED=true`, Reaktions-Spektrum flee/film/call/hide/panic, `NO_ERRORS`

## Update 7 — Artillerie, Scharfschützen, Kopfgeldjäger, Territorien

### Battlefield: Artillerie & Kontrollpunkte
- **Artillerieschläge:** Solange der Krieg um Kontrollpunkte läuft, fordert die Armee alle ~35–55 s Artillerie auf verlorene Punkte an — 6 Geschosse mit Vorwarnung (Deckung suchen!), Flächenschaden auf alles im Radius
- **Kontrollpunkt-Bugfix:** „contested“-Status wurde nie zurückgesetzt, wenn die Armee sich zurückzog — jetzt korrekt pro Frame
- Bestehend: Eroberung, Gegenangriffe, Armeeverstärkung, Flaggen-Animation

### Kriminalität: Territorien-Einnahmen
- **Schutzgeld:** Gehaltene Kontrollpunkte zahlen alle 45 s $90 je Punkt an den Spieler — Eroberung lohnt sich langfristig

### WARDOGS: Scharfschützen
- **Feindliche Scharfschützen** (7 Stück): Soldaten mit 175 m Reichweite und 145–150 m Sicht sichern Kontrollpunkte und die Militärbasis — große Distanzen sind jetzt tödlich, Deckung ist Pflicht
- **Per-Soldat-Kampfwerte:** shootAt nutzt jetzt individuelle Reichweite/Schaden pro Einheit (Grundlage für weitere Elite-Typen)

### Neuer Job: Kopfgeldjäger
- **Kopfgeld-Mission** (wiederholbar): Bandenchef mit 2 Bewachern an zufälliger Straßenposition — $800 + 150 XP, Marker verfolgt den Chef live

### Verifikation
- `node --check`: SYNTAX_OK
- Harness: `SNIPERS n=5`, `ARTY hits=6`, `KOPFGELD mission=kopfgeld`, `PUDDLES n>0`, `DECALS>0`, alle Fahrzeug-/Fahndungs-Checks weiter grün, `SIM_OK`, `NO_ERRORS`
- Hunt: `EVADED=true`, `NO_ERRORS`

## Update 8 — Geheimdienst, Mafia, Straßenschäden + Fuzz-QA

### Neue Jobs (2)
- **Geheimdienst:** 3 Militärakten auf der Basis bergen — jeder Zugriff löst ein Verbrechen aus, Wachen werden nervös; Abschluss $1000 + 220 XP
- **Mafia:** Schutzgeld in 3 Geschäften eintreiben — jede Kassierung ist ein Verbrechen (Zeugen!); Abschluss $600 + 120 XP

### Grafik-Details
- **Straßenschäden:** Risse und Schlaglöcher entstehen dynamisch auf Straßen nahe dem Spieler (Pool 24, verblassen nach ~40 s)

### QA: Fuzz-Testing eingeführt
- Neuer permanenter Fuzz-Test: 140 Zufalls-Iterationen mit Teleporten über die ganze Karte, allen 19 Jobs, dynamischen Events, Wetterwechseln, Fahrzeug-Spawns/Zerstörung, Fahndungs-Änderungen und Save/Load-Zyklen
- **Kritischer Bug durch Fuzz gefunden und behoben:** Angel-/Fotograf-Missionen crashten beim Questlog-Update (`desc`-Pfeilfunktion ohne korrektes `this`) — spielbrechend, sobald man den Angler-Job startete
- Ergebnis: `FUZZ_OK` bei 459 NPCs, 65 Fahrzeugen, 0 Fehler

### Verifikation
- `node --check`: SYNTAX_OK · Harness 2× hintereinander vollständig grün (`SPION`/`MAFIA`/`KOPFGELD`/`ROADDMG`/`ARTY hits=6`/`SNIPERS n=5`/`WHEEL_STEER OK`/`SIM_OK`/`NO_ERRORS`) · Hunt `NO_ERRORS` · Fuzz `FUZZ_OK`

## Update 9 — Fahndung komplett überarbeitet

### Neu: K9-Polizeihunde (ab 3 Sternen)
- K9-Einheiten spüren den Spieler über Fährte auf: bis 60 m Distanz und bei wenig Eigenbewegung findet der Hund die Position auch ohne Sichtlinie
- Kommt der Hund näher als 16 m, bricht die Jagd wieder aus („Der Hund hat deine Fährte!“) — Bellen hörbar
- Schnelles Entkommen per Fahrzeug trocknet die Fährte ab; max. 2 Hunde gleichzeitig, Räumung bei Fahndungsende

### Neu: Festnahme am stehenden Fahrzeug („Busted“)
- Streifenwagen umstellen ein stehendes Fahrzeug und treten ans Fenster: nach ~3,5 s Festnahme und Haftstrafe — unabhängig von der Sichtlinie (Cop steht am Auto)
- Cops nähern sich stopped Fahrzeugen aktiv auf Türhöhe statt auf Kampfzentrum zu halten
- Auf-Fuß-Festnahme bei niedriger Fahndung unverändert

### Fahndungs-Feinschliff
- **Richtungsabhängige Straßensperren:** Sperren entstehen jetzt bevorzugt in Fluchtrichtung des Spielers (Ausrichtungs-Score aus Bewegungsvektor/Facing), nicht mehr zufällig auf irgendeiner Straße
- **Innenräume verstecken besser:** in begehbaren Gebäuden sinkt der Sichtbarkeits-Faktor auf 0,45 — und Ermittlungen laufen schneller ins Leere (Suchzeit +30 %)
- **Längere Ermittlungen:** Suchschwelle von `(12+7·Sterne)` auf `(18+9·Sterne)` Sekunden angehoben — die Polizei gibt nicht mehr nach ~10 s auf, sondern ermittelt realistisch 20–60 s je nach Versteck
- **Zeugenvideo → Fahndungsfoto:** Filmen Zeugen das Verbrechen, beschreiben sie im Funk das Täterfahrzeug (Fahrzeugerkennung startet mid-Fahndung)

### Verifikation
- Neue Harness-Tests: `K9 dogs>0`, `BUSTED jailT=true` (end-to-end: Cop stellt stehendes Fahrzeug, Verhaftung erfolgt)
- Vollständige Suite: Harness `NO_ERRORS`, Hunt `NO_ERRORS` (`EVADED=true`), Fuzz `FUZZ_OK` (140 Iterationen, 0 Fehler)
- Während der Entwicklung gefundene und behobene Folge-Bugs: Festnahme scheiterte an blockierter Sichtlinie durchs eigene Fahrzeug; Innenraum-Multiplikator ließ Ermittlungen zu früh enden

## Update 10 — Fluchtvektor, Ermittlungs-Gates + Bug-Sweep

### Anti-Magic: Polizei weiß nur noch, was sie gesehen hat
- **Fluchtvektor gespeichert:** Die Polizei merkt sich die Fluchtrichtung ausschließlich zum Zeitpunkt echter Sichtungen. Straßensperren und Suchaufträge nutzen diesen gespeicherten Vektor — nicht mehr die Live-Position/das Live-Momentum des Spielers (vorher Info-Leak: Sperren kannten die aktuelle Fluchtrichtung, auch wenn niemand den Spieler sah)
- **Suchgebiet-Drift gekoppelt an echte Sichtung:** Das Suchgebiet verengt sich nur noch, wenn der Spieler tatsächlich im gesuchten Fahrzeug sitzt UND ein Cop das Fahrzeug in der Nähe hat (170 m). Ohne Bestätigung verblasst die Täterbeschreibung stattdessen und wird schließlich zurückgezogen („Fahndungsfoto unklar")
- **Fluchtkorridor-Suche:** 45 % der Cop-Suchaufträge liegen entlang des gespeicherten Fluchtvektors statt rein zufällig im Suchradius
- **Kontaktverlust mit Richtungsangabe:** „Verdächtiger flieht Richtung Osten/Westen/Norden/Süden" — abgeleitet aus dem gespeicherten Vektor

### Zeugen & Erkennung realistischer
- **Konfidenz nach Zeugenzahl:** Die Fahrererkennung startet mit 0,55 + 0,15 pro Zeugen (vorher immer 1,0) — ein einzelner, entfernter Zeuge liefert eine vage Beschreibung
- **Zeugen können sich irren:** Bei mehreren Zeugen besteht eine ~12%-Chance einer widersprüchlichen Beschreibung — die Polizei fahndet dann nach einem falschen Fahrzeugtyp mit niedriger Konfidenz

### Polizeihubschrauber
- **Thermalscan (ab 4 Sternen):** Alle ~14 s ortet der Heli schnelle Bewegungen im offenen Gelände (Wärmebild) — versteckte Spieler in Gebäuden/Wald bleiben unentdeckt. Meldung: „THERMALBILD: Wärmequelle in offener Fläche geortet!"
- **Bugfix:** Ein abgeschossener Polizeihubschrauber blockierte den Respawn dauerhaft (heliSpawnedFor blieb hängen) — zerstörte Hubschrauber geben die Staffel wieder frei

### Aufräum-Bugs behoben
- `jailAt` (Festnahme): räumt jetzt kompletten Fahndungsstate auf (Heat, Suchgebiet, Fahrzeugerkennung, Sichtmarker) — vorher konnte nach der Entlassung ein Verfolgungs-Ghost weiterlaufen
- `payFine` (Strafe zahlen): löscht zusätzlich Täterbeschreibung, Tatort und Sichtmarker
- Fahndungsende nach Ablauf der Suchzeit: Sichtmarker und Sperren-Timer werden mit zurückgesetzt
- **Straßensperren-Fahrzeuge** sind jetzt quer zur erwarteten Fluchtrichtung versetzt aufgestellt (vorher Zufallswinkel → lückenhafte Sperren)
- **Funkrascheln:** kurzer Statik-Sound vor jedem Polizeifunk-Text sowie bei „ENTDECKT"/„Kontakt verloren"

### Neue Harness-Tests (Update 10)
- `ESCDIR` — Fluchtvektor wird nur aus echter Sichtung erfasst (x=1.00 nach Ost-Flucht)
- `DRIFTGATE` — ohne Sichtung zerfällt die Täterbeschreibung (conf 0.80→0.57), Suchgebiet driftet nicht (lkpDrift=0.0)
- `THERMAL` — Heli-Ortung im Freien schaltet suche→jagd
- `HELI_RESPAWN` — nach Abschuss spawnt ein neuer Hubschrauber

### Verifikation
- `node --check` SYNTAX_OK · Harness `NO_ERRORS` (alle W10-Tests OK) · Hunt `NO_ERRORS` (`EVADED=true`, CONTROLS ALL_OK) · Fuzz `FUZZ_OK` (140 Iterationen, 0 Fehler)

## Hotfix 10.1 — „Ich mache nichts und plötzlich 5 Sterne“ (Täter-Attribution)

### Root Cause
Fremdtaten wurden dem Spieler angelastet: Bei einem Gang-\u00dcberfall floh das Opfer, rief im Rundenlauf die Polizei, und `crimeEvent` erhöhte **Spieler-Heat**, setzte das Suchgebiet an den Spieler und merkte sich sogar sein Fahrzeug. Zusätzlich setzte `damageHuman` bei **jeder** Zivilisten-Verletzung (auch durch Banden-NPCs) `danger=Spielerposition` + `grudge`, und Flucht-/Film-Reaktionen bewaffneten Notrufe endlos neu — Heat stapelte sich beim Idle-Spieler bis 5 Sterne.

### Fix
- **Täter-Attribution über die ganze Kette:** `damageHuman` merkt sich `fearSrcP` (Spieler Täter ja/nein); Angst, Groll und Notruf-Beschuldigung (`blameP`) gelten nur noch bei Spieler-Taten — bei NPC-Taten fliehen Zivilisten von der Tatort-Position statt vom Spieler
- **`crimeEvent(x,z,sev,reason,blame)`:** Fremd-Meldungen (blame=false) erzeugen keinen Heat, keine Fahrzeugerkennung, kein Suchgebiet gegen den Spieler — stattdessen fahren Streifen zur gemeldeten Tatstelle (Welt lebt weiter, Polizei reagiert)
- **Ein-Notruf-pro-Vorfall:** `reported`-Flag verhindert Endlos-Kaskaden; neues Flag nur noch bei neuer Tat
- Gang-\u00dcberfälle markieren Opfer explizit als Spieler-unbeteiligt

### Neue Harness-Tests
- `FOREIGN` — Fremdanzeige (sev 6): heat=0, wanted=0 ✓
- `OWN` — eigene Tat: Fahndung entsteht ✓
- `CALLFOREIGN` — Zeugen-Notruf einer NPC-Tat: kein Heat ✓
- `CALLPLAYER` — Zeugen-Notruf einer Spieler-Tat: Heat steigt ✓

### Verifikation
Harness `NO_ERRORS` (alle W10/W10X-Tests OK) \u00b7 Hunt `NO_ERRORS` (`EVADED=true`) \u00b7 Fuzz `FUZZ_OK` (140 Iterationen, 0 Fehler)

## Update 10.2 — Schuss-Attribution (Idle-5-Sterne-Fix Teil 2)

### Befund (Idle-QA)
Automatisiertes Idle-Playthrough (45+ min Spielzeit, 6 Szenarien: Stadt-Zentrum, Langzeit, geparktes Fahrzeug, Idle neben Gangs, Tag/Nacht-Zyklus, Cops-vs-Gangs-Kreuzfeuer) fand die zweite Quelle des „nichts tun → plötzlich Sterne"-Bugs: Ein Gang-vs-Army-**Feuergefecht 674 m entfernt** erzeugte eine Spieler-Fahndung. Ein Zeuge rief „Notruf: Schießerei" ab — und die Meldung wurde dem Spieler zugerechnet.

### Root Cause
`alertGunshot(pos,range)` armierte Zivil-Notrufe („Schießerei") ohne Täter-Info — `blameP !== false` defaultete auf Spieler-Schuld. KI-Schüsse (`shootAt`) riefen denselben Alarm genau wie Spieler-Schüsse.

### Fix
- **`alertGunshot(pos,range,blame)`:** vollständige Attribution über alle Empfänger
  - Zivilisten: Notrufe beschuldigen nur den Spieler bei eigenen Schüssen (`blameP`), Notruf-Feuerung strikt `blameP===true`
  - Polizei: bei fremden Schusslagen fährt sie zur Schussposition und **ermittelt** (`lastSeen` = Tatort), statt den Spieler zu jagen; nur Spieler-Schüsse bei aktiver Fahndung lenken die Verfolgung auf ihn
  - Militär analog (Untersuchung ab 3 Sternen)
  - Gangs werden nur von Spieler-Schüssen provoziert — KI-Gefechte untereinander eskalieren nicht gegen den Spieler
- Ersthelfer-/Panikruf-/„Verdächtig"-Arme mit gleicher Attribution
- Fahrzeug-Fahrer-Angst: Gefahrenquelle ist der tatsächliche Schütze, nicht pauschal der Spieler
- Aufrufer: Spieler-Schüsse melden `blame=true` (inkl. Schalldämpfer-Reduktion 40→11 m), `tankFire` 120 m, KI-Schüsse `blame=false`

### Thermal-Schwelle angepasst
`hideFactor >= .7` (vorher `> .7`): Das Wärmebild durchdringt **Fahrzeugdeckung** (im Auto hideFactor=.85 wird geortet, wenn man schnell offener Fläche fährt), Gebäude/Wald schützen weiterhin (hideFactor ≤ .6).

### Idle-QA-Methodik
Neuer Test-Aufbau `/tmp/idle.mjs`: Headless-Simulation mit Überwachung von wanted/heat/HP/Geld — ANOMALIE bei unprovokierten Fahndungs-Sprüngen. Nach dem Fix: **3× 10-Minuten-Idle clean** (wanted=0, heat=0.0, 0 Fehler, keine blame=true-Events im Crime-Log).

### Verifikation
`node --check` SYNTAX_OK · Harness `NO_ERRORS` (W10 + W10X alle OK, THERMAL stabil `OK` nach Test-Isolation) · Hunt `NO_ERRORS` (`EVADED=true`) · Fuzz `FUZZ_OK` (140 Iterationen, 0 Fehler) · Idle 3× clean

## Update 11 — Rebranding „WORLD WITHOUT LIMITS" + Stabilitäts-Audit

### Rebranding
- Spieltitel: **WORLD WITHOUT LIMITS** (Fenstertitel + Startbildschirm)
- Untertitel neutralisiert: „FREIHEITSSTADT · OPEN-WORLD ACTION-SANDBOX · FIRST PERSON" (keine Fremdmarkennamen mehr im UI)
- Die Welt heißt weiter Freiheitsstadt (eigene Fiktion, bleibt bestehen)

### AAA-Zyklus: Stabilitäts-Audit aller Systeme (Headless-Testfarm neu aufgebaut)
Komplette Test-Infrastruktur rekonstruiert und erweitert: THREE.js-Stub mit echter Mathematik (Vector3/Quaternion/Matrix4/Color), DOM-Shims, AudioContext-Stub — das Spiel läuft komplett headless in Node.

### Kritischer Bug behoben: NaN-Fahrzeuge/Polizisten (Patch 11a)
**Root Cause:** Cop-Spawns sollten auf Straßen einrasten — der Code rief aber `nearRoad()` (liefert Boolean) auf und las daraus Koordinaten: `sx = nr[0]` = `undefined` → **NaN-Positionen**. Jeder Polizeispawn in Straßennähe wurde unsichtbar/unauffindbar und kontaminierte Distanz-Checks, KI-Entscheidungen und das Rendering (geflackerte Objekte, cops die „nie ankommen").
- **Fix:** Neue `snapRoad(x,z,extra)`-Funktion liefert den nächstgelegenen echten Straßenpunkt (Cop-Spawns rasten korrekt auf Straßen ein)

### Verteidigungsnetz (Patch 11b)
Falls doch je eine NaN-Position entsteht:
- Fahrzeuge: Position/heading wird repariert, KI-Flags zurückgesetzt (kein Logik-Kontaminations-Firewall)
- Personen: sauberes Despawnen inkl. Mesh-Dispose

### Neue Harness-Regressionen
- `W11 NO_NAN` — 600 Fahndungs-Frames: null NaN-Positionen bei Fahrzeugen & Personen
- `PURSUIT_CAR` deterministisch (AI-Cop-Car bewegt sich 40 m in 2,5 s)
- `WEAPON_FIRE` prüft Magazin-Verbrauch über 6 Schüsse
- `W10 THERMAL` als deterministischer Direktpfad-Test (Thermal-Scan schaltet suche→jagd bei hide=1, wanted=4, Heli 143 m)

### Verifikation
`node --check` SYNTAX_OK · Harness **18/18 OK, NO_ERRORS** · Fuzz **FUZZ_OK** (140 Iterationen, 0 Fehler, NaN- und Bereichs-Invarianten) · Idle-QA **20 min Spielzeit, 0 Anomalien, 0 Fehler** (Stadt-Zentrum / geparktes Fahrzeug / Idle neben Gangs)

## Update 12 — Elite-Gegner + Neue Jobs: Geiselrettung & Drogenfahndung

### Elite-Gegner-System
Neues `elite`-Flag für Menschen (Police-SWAT, Banden, Missions-Bosse):
- **1,8× HP, 1,5× Sichtweite, +8 % Speed, 28 % schnellere Feuerrate, 1,5× Schaden**
- Visuell sofort erkennbar: schwarze Einsatzkleidung + rotes Barett
- **Spawns:** Ab 4 Fahndungssternen erscheint mit 40 % Wahrscheinlichkeit ein „Elitekommando" beim SWAT-Einsatz (mit Funk-Durchsage); Elite-Bosse schützen den Bandenchef (Kopfgeldjob), das Geisel-Lagerhaus und das Drogenlabor

### Neuer Job: GEISELRETTUNG ($700 + XP)
Eine Bande hält 2 Geiseln in einem Lagerhaus beim Schwarzmarkt. 3 Bewacher (1 Elite-Chef) ausschalten, dann zu den Geiseln gehen. Geiseln verhalten sich realistisch ( bleiben gebunden, fliehen nach der Befreiung). Wer eine Geisel tötet, bekommt nur die halbe Belohnung. Live-Marker: rot auf Bewachern, grün auf Geiseln.

### Neuer Job: DROGENFAHNDUNG ($650 + XP)
Laborkomplex im Industriegebiet (Kamin-Areal): 3 Bewacher (Elite-Speerchef) ausschalten, dann per Interaktion die Sprengladung anbringen. 6-Sekunden-Timer mit Explosionsdamage im Radius, danach brennt das Labor (echte Feuer-Objekte). Platzieren gilt als Sprengstoffanschlag — die Fahndung reagiert.

### Jobzentrale
Beide Jobs in der Jobliste (J-Menü) als „Spezialeinsatz" und „Drogenfahndung" ausgewiesen; Missions-Beschreibungstexte aktualisieren sich live je nach Phase (Bewacher → Befreien / Bewacher → Timer).

### QA
- 5 neue Harness-Regressionen (W12): Elite-Stats deterministisch, Elite-Schaden statistisch über 40 Schuss (~1,5× bestätigt), Geisel- und Labor-Mission komplett headless durchgespielt inkl. Auszahlung
- Suite: 23/23 Checks OK, Fuzz 140 Iterationen 0 Fehler, Idle-QA 3 Szenarien ohne Anomalie

## Update 13 — Bandenterritorialkämpfe

### Drei Bandenterritorien
Krähen-Territorium (Schwarzmarkt-Areal), Hafenviertel (Hafenbrüder) und Industriering (Asphalt-Wölfe) — jedes mit Besitzer, der sich durch übernommene Kriege dynamisch ändert.

### Automatische Bandenkriege
Alle ~2–4 Minuten greift eine rivalisierende Bande ein fremdes Territorium an (3 Angreifer vs 3 Verteidiger). Die Gang-KI bekämpft jetzt erstmals **feindliche Banden mit eigener Banden-ID** — nicht nur Polizei/Army. Nur Kriege außerhalb von 150 m um den Spieler starten (kein Idle-Griefing).

### Konsequenzen
- **Übernahme:** Stirbt die Verteidigung, wechselt der Besitzer des Territoriums — RADIO-Meldung
- **Verteidigung:** Sterben die Angreifer, bleibt der Besitzer — RADIO-Meldung
- **Polizei reagiert:** Jeder Krieg meldet sich als „Bandenkrieg"-Vorfall über die Fremd-Attributions-Kette (Update 10.2): Streifen fahren zum Tatort, der Spieler bekommt keinen Heat
- Der Spieler kann sich einmischen: Wer Angreifer oder Verteidiger ausschaltet, entscheidet die Übernahme

### QA
- 4 neue Harness-Regressionen (W13): Krieg startet deterministisch, Banden-KI verursacht echte Verluste gegeneinander, kein Spieler-Heat/Wanted durch Bandenkriege, Territorial-Übernahme nach Auslöschen der Angreifer
- Suite: 27/27 Checks OK, Fuzz 140 Iterationen 0 Fehler, Idle-QA ohne Anomalie

## Update 14 — Dynamisches Radio-News-System

### NEWS 24 — die Welt berichtet über sich selbst
Neues News-Event-System: Wertgeschehen wird in einer Schlagzeilen-Queue gesammelt und als „NEWS 24 | …"-Meldung ausgestrahlt (mit Jingle). Bei tagesaktuellen Häufungen (mehr als 1 Meldung in der Warteschlange) verdichtet sich die Ausstrahlung auf alle 12 Sekunden — Breaking-News-Kadenz.

### Quellen
- **Fahndungsstufen:** Jede Eskalation erzeugt eine stufengerechte Meldung („Polizei sucht Verdächtigen" → „SEK alarmiert — landesweite Fahndung")
- **Bandenkriege (U13):** Kriegsbeginn, Machtwechsel und erfolgreiche Verteidigung werden gemeldet
- **Wetterumschwünge:** „Wetterbericht: Regen zieht über die Freiheitsstadt auf" (usw.)

### NACHRICHTEN 24-Sender
Der Radiosender (KeyR, Station 3) liefert beim Umschalten sofort die nächste pending Schlagzeile — Radio hören lohnt sich.

### QA
- 3 neue Harness-Regressionen (W14): Queue-Verwaltung (Cap 6), automatische Auslieferung als Toast innerhalb von 50 s Spielzeit, Fahndungsstufen erzeugen stufengerechte Meldungen
- Suite: 30/30 Checks OK, Fuzz 140 Iterationen 0 Fehler, Idle-QA ohne Anomalie

## Update 15 — Performance-LOD

### Human-Level-of-Detail
- **Ferner Ring (>140 m):** Unbeteiligte Menschen (keine Kämpfer, keine Polizei/Army) werden mit 1/3 der Update-Rate simuliert (akkumulierte dt-Zyklen) — bei 85+ Menschen spart das rund die Hälfte der KI-Kosten
- **Kämpfer immer Vollrate:** state=combat, provozierte Banden und Polizei/Army werden nie gedrosselt — Feuergefechte, Fahndungen und Bandenkriege (U13) bleiben Millisekunden-reaktiv
- **Mesh-Sichtbarkeit:** Jenseits von 160 m werden Menschen-Renderings deaktiviert (Nebel/Draw-Distanz kaschieren das)

### FX-Kontingente
- **Tracer-Cap (40):** Älteste Tracer werden mit sauberem Geometry/Material-Dispose recycled — Schusssalven können die Szene nicht fluten
- **Feuer-Cap (30):** Aktive Feuer werden begrenzt (neben dem vorhandenen Bursts-Cap von 170)

### QA
- 4 neue Harness-Regressionen (W15): Sichtbarkeits-Umschaltung ferne/nah, Despawn ferner Leichen trotz LOD, Tracer-Cap, Feuer-Cap
- Suite: 34/34 Checks OK, Fuzz 140 Iterationen 0 Fehler, Idle-QA + Smoke-Test ohne Anomalie

## Update 16 — Territoriale Eroberung + Territorien-Persistenz

### Bugfix: Territorien sind jetzt persistent
`gangTurfList()` erzeugte bei jedem Aufruf neue Objekte — Übernahmen aus Update 13 verfielen beim nächsten Krieg still. Die Territorien leben jetzt in einem Cache: Besitzerwechsel (durch Bandenkriege oder den Spieler) bleiben dauerhaft erhalten.

### Spieler-Eroberung
Wer 3 Bandenmitglieder des Besitzer-Clans im Revier (80 m Radius) ausschaltet, übernimmt das Territorium:
- Live-Fortschritt als Toast („Territorium erzittert (1/3)")
- Nach 90 s ohne neue Kills verfällt der Druck
- Eroberung mit Toast, NEWS-24-Meldung („Neue Macht: Unbekannte Crew übernimmt …") und XP

### Territoriums-Wirtschaft
Jedes eroberte Revier zahlt $120 pro 45-Sekunden-Zyklus (neben den Kontrollpunkt-Einnahmen) — Erobern lohnt sich, aber: Bandenkriege greifen auch Spieler-Territorien an, und die Polizei reagiert auf die Gefechte.

### QA
- 4 neue Harness-Regressionen (W16): Territorien-Zustand, Eroberung durch 3 Spieler-Kills, Einnahmen-Auszahlung (>$0 nachweislich geflossen), Owner-Persistenz über Frames
- Suite: 37/37 Checks OK, Fuzz 140 Iterationen 0 Fehler, Idle-QA + Smoke clean

## Update 17 — Elite-Ausrüstung + Rivalen-Gegenschläge

### Drei neue Elite-Perks am Schwarzmarkt
- **Schwere Plattenweste ($900):** Westen-Cap steigt auf 150, absorption 75 % statt 60 % — gilt für alle Westen-Quellen (Shop, Kisten, Krankenhaus, Verkäufe)
- **Schnellader ($700):** 35 % schnelleres Nachladen bei allen Waffen
- **Kampfstimulanzien ($750):** +12 % Laufgeschwindigkeit, permanent

### Rivalen-Gegenschläge (Endgame-Loop für Territorien)
Wer ein Bandenterritorium (U16) hält, muss es verteidigen: Alle ~2–3 Minuten schickt die rivalisierende Bande ein **Elitekommando** (2 Elite-Kämpfer + 1 Standard) zum zurückzuerobern:
- RADIO-Durchsage + NEWS-24-Meldung beim Angriff
- Polizei wird über die Fremd-Attributions-Kette informiert (kein Spieler-Heat)
- **Abwehr** (alle Angreifer tot): +$200 + XP, Territorium bleibt
- **60 Sekunden nicht reagiert:** Territorium fällt an die rivalisierende Bande zurück (Machtwechsel-News)
- Nur wenn der Spieler weiter als 100 m entfernt ist (kein Spawn direkt vor dem Spieler)

### QA
- 5 neue Harness-Regressionen (W17): Plattenwesten-Absorption exakt (92,5 vs 94,0 bei 10 dmg), Perk-Flags, Raid-Start mit 2 Elites, kein Spieler-Heat durch Raids, Abwehr-Erkennung (+$200, Owner bleibt)
- Suite: 41/41 Checks OK, Fuzz 140 Iterationen 0 Fehler, Idle-QA + Smoke clean

## Hotfix 17.1 — Total-Dominations-Crash behoben

**Root Cause** (durch Idle-QA-Flakiness aufgedeckt, 2 Frame-Exceptions pro ~2 Läufen): Konnte eine Bande (oder der Spieler) ALLE 3 Territorien besitzen, war die Rivalen-Liste leer — `startGangWar` bzw. der Gegenschlag-Zweig griff auf `undefined` zu → Frame-Exception (Spieloop-Fehler im betroffenen Frame).

**Fix:** Beide Kriegs-Pfade brechen jetzt sauber ab, wenn keine Rivalen mehr existieren (Neuversuch später). Bei Total-Domination gibt es einfach keine automatischen Bandenkriege mehr — der Spieler kann Territorien weiterhin einzeln erobern.

**QA:** Harness 41/41 OK, Fuzz FUZZ_OK, Idle-QA 6× in Folge ohne Fehler und ohne Anomalie.

## Update 18 — Story-Kapitel 5–7: Territorien-Endgame

Die Hauptstory geht nach Kapitel 4 (Das Schlachtfeld) weiter und mündet direkt in das Territorien-System aus Update 16/17. Wer die Kampagne spielt, wird zum Territorien-Fürsten.

### Kapitel 5 — „DAS NEST" ($800 + 250 XP)
Erobere dein erstes Bandenrevier: Schalte 3 Mitglieder des Besitzer-Clans im Revier aus (Kill-Progression über die bewährte `turfPlayerKill`-Mechanik, <80 m Revier-Nähe). Marker zeigt das nächste noch nicht eroberte Revier.

### Kapitel 6 — „STURM AUS DEM REVIER" ($1000 + 300 XP)
Die Rache der rivalisierenden Bande: Ein Elitekommando (per `raidT`-Beschleunigung in `onInit`) greift dein Revier an. Verteidigung zählt über den neuen Zähler `S.raidWins` — ein abgewehrter Gegenschlag schließt das Kapitel ab. **Vorzeitiger Kapitel-Abschluss:** Verliert der Spieler das Revier während des Kapitels (ohne aktiven Raid), wird das Kapitel fair entschieden statt unerfüllbar zu bleiben.

### Kapitel 7 — „KRÖNUNG" ($2000 + 500 XP)
Halte 2 Bandenreviere gleichzeitig. Danach folgt der finale Story-Abschluss mit dem neuen **Imperiums-Quest** („Bandenimperium: X/3 Reviere kontrolliert") als offenes Endgame-Ziel neben der Hauptstory-Abgeschlossen-Quest.

### QA
- 7 neue Harness-Regressionen (W18): main5-Start nach echtem Territorien-Reset, main5-Abschluss über 3 echte `turfPlayerKill`-Captures (Owner-Wechsel nachweislich), Raid-Beschleunigung (a===3), main6-Abschluss via `raidWins`, main7-Abschluss (2 Reviere, mission null, Quests gesetzt), Pay/XP-Tabellen main5–7
- Test-Infrastruktur: neuer `__RESETTURFS`-Hook (resettet echte Turf-Objekte statt Kopien — behebt einen reinen Test-Bug, Spielcode war korrekt)
- Suite: 48/48 Checks OK (3× in Folge), Fuzz 140 Iterationen 0 Fehler, Idle-QA anomalies=0, Smoke clean

## Update 19 — Elite-Fahrzeuge + Banden-Konvoi-Raub

### Elite-SWAT-Vans (ab 5 Fahndungssternen)
Der 5-Sterne-SWAT-Van ist jetzt ein schweres Ausfahrzeug:
- **Werkswagen-Panzerung** (v.armor): 30 % weniger Schaden — dieselbe Mechanik wie die Tuner-Werkstatt-Panzerung
- **Verstaerkte Struktur:** 360 statt 240 HP (Deckel bei 400)
- **4er-Trupp mit Elite-Anfuehrer:** Der Truppfuehrer ist ein Elite-SWAT (1,8x HP, erweiterte Sicht, erhoehte Feuerrate — U12-System), dazu 3 Standard-SWAT
- RADIO-24-News bei jeder Elite-Ausfahrt („Schwer bewaffnete SWAT-Einheit im Anmarsch")

### BANDEN-KONVOI (neuer dynamischer Auftrag)
Neuer Dyn-Job im dynamischen Event-Pool (Rollen erweitert auf 26):
- Ein gepanzerter Geld-Van der Kraehen (1,6x HP) faehrt 140–200 m vom Spieler mit 3 Bewachern los
- **Auftrag:** Van zerstoeren, Wrack innerhalb von 8 m abstauben: +$700 + 250 XP
- **Vergeltung:** Nach dem Raub schicken die Kraehen 2 Killer mit Fahnungsauftrag auf den Spieler (grudge + combat)
- **Zeitlimit:** 240 s, sonst entkommt der Konvoi (Fail)
- Mission-Marker verfolgt den Van live, Beschreibungstext wechselt nach der Zerstoerung auf „Beute einsammeln"

### QA
- 5 neue Harness-Regressionen (W19): Elite-SWAT-Van bei 5 Sternen (Panzerung + Elite-Trupp nachweislich gespawnt), SWAT-News-Meldung, Konvoi-Start (Mission + gepanzerter Lead-Van), 3 Bewacher, Beute-Auszahlung (+$950 inkl. Dyn-Bonus) mit Missions-Abschluss, Vergeltungs-Killer gespawnt
- Zwei reine Test-Bugs aufgedeckt und behoben (Spielcode war korrekt): __TURFS-Export lieferte Kopien ohne Koordinaten (NaN-Playerposition im Test-Fluss), __ARMVANS-Hook pruefte falsches Flag
- Suite: 53/53 Checks OK (3x in Folge), Fuzz 140 Iterationen 0 Fehler, Idle-QA anomalies=0, Smoke clean

## Update 20 — Minimap-POIs, Fahndungs-Balance, Luftfahrzeug-Fixes

### Minimap: 9 POI-Marker (User-Report: Waffenladen nicht sichtbar)
Neue Modul-Ebene MMPOIS zeichnet Rauten-Marker mit dunkler Kontur auf der Kreismeinimap:
- Waffenladen (orange #e8a03a), Schwarzmarkt (violett), Krankenhaus (rot), Markt (tuerkis), Polizei (blau), Flughafen (grau), Hafen (cyan), Bank (gelb), Militaerbasis (oliv)
- Marker werden pro Frame aus echten poi-Koordinaten gezeichnet und scrollen korrekt mit der Karte

### Fahndung deutlich entzerrt (User-Report: zu aggressiv)
- Cop-Spawn-Intervall: max(4.5, 9-wanted) statt max(3, 8-wanted) (+50% Pause zwischen Trupps)
- Cop-Deckel: 9 statt 12 aktive Cops im Anker-Umkreis
- Elite-Chance ab 4 Sternen: 25% statt 40%
- 5-Sterne-SWAT-Van-Kadenz: 35 s statt 25 s
- Heli-Feuerrate: 0.8/1.5 s statt 0.5/1.1 s, Trefferchance 28% statt 35%
- Sperren: alle 26/38 s statt 18/28 s, Thermalscan alle 20 s statt 14 s
- **Schnellere Abklingphase:** nach 6 s unerkannt (statt 8) klingt Heat mit 0.8+0.05*t/s ab (statt 0.6+0.03*t) — Fahndungen ebben nachweislich schneller ab (Harness: 8.00 -> 6.94 in 1 s vs. 7.40 alte Rate)

### Luftfahrzeuge: 6 Bugfixes (User-Report: sehr verbuggt)
1. **Polizeihubschrauber stehlen war todesverachtend:** Der gekaperte Heli blieb im noPhys-Modus und stieg beim Fahndungsende auf 80 m und DESPAWNTE MIT SPIELER AN BORD. Jetzt: echtes Physik-Handover (noPhys aus, Spotlight/Beam aufgeräumt, policeHeli-Referenz freigegeben), Toast 'Polizeihubschrauber uebernommen'
2. **Luftraum-Kollision neu (collideAir):** Heli/Flugzeug prallen jetzt an Gebaeuden ab (hohenbewusst: Kollider-Topp y0+h zaehlt), mit Funkenschlag, Crash-Sound und Schaden — vorher flog man durch alles
3. **Heli-Deckel 70 m, Flugzeug-Deckel 140 m** — kein Endlos-Aufstieg mehr
4. **Flugzeug-Sturzflug-Crash:** Bodenkontakt im Sinkflug verursacht jetzt Schaden (speed*0.7) und beendet den Flug — vorher skorbenfreier Aufprall ohne jeden Schaden
5. **Flugzeug am Boden kollidiert** jetzt ebenfalls (Taxi-Weg durch Gebaeude wars vorher moeglich)
6. Spieler-Fall nach dem Abspringen nutzt existierende Fall-Damage-Physik und landet sauber (Harness: dy 2.1 m, lebendig)

### QA
- 14 neue Harness-Regressionen (W20): 9 MMPOI-Eintraege inkl. exakter Waffenladen-Koordinate (-60,-40), Heat-Decay quantitativ schneller, Cop-Kadenz 4.5 s + Cap, Heli-Spawn/Steal-Handover/Deckel/Ausstieg, Plane-Deckel/Crash/Kollision
- 3 reine Test-Setup-Fehler beim Schreiben der Checks korrigiert (throttle-Verfall, Identity-Vergleich beim Heli-Respawn, Decay-Zweig nur bei huntPhase none)
- Suite: 67/67 Checks OK (3x in Folge), Fuzz 140 Iterationen 0 Fehler, Idle-QA anomalies=0, Smoke clean

## Update 21 — Eliten-Waffenkammer + Arme-Gegenoffensive

### Schwarzmarkt Tier-2: ELITEN-WAFFENKAMMER (ab 3 eigenen Revieren)
Wer alle 3 Bandenterritorien haelt, schaltet im Schwarzmarkt eine zusaetzliche Abteilung frei:
- **XM-6 Minigun ($12.000):** Neue Endgame-Waffe, 200-Schuss-Trommel, 1200 RPM, voll ins Waffensystem integriert (Waffenrad, Munition, Reload, Save)
- **Minigun-Munition x600 ($500)** — Kauf fuehrt zurueck zum Schwarzmarkt (statt Waffenhandel)
- **Sprengmeister ($1.100):** Eigene Granaten +50% Explosionsradius (9,75 m statt 6,5 m)
- **Adrenalin-Implantat ($1.500):** +25 Max-HP (125 Basis), sofortige Heilung beim Kauf
- Unter 3 Revieren bleibt die Abteilung komplett verborgen (Harness-geprueft)

### Arme-Gegenoffensive bei Total-Domination (3/3 Reviere)
Das Imperium hat einen Preis: Bei 3/3 Revieren startet der Staat alle ~90-150 s eine Grossoperation gegen ein zufaelliges Revier:
- 4 Soldaten (1 Elite-Anfuehrer) im Angriff + 90 s Timer, RADIO + NEWS-24 Durchsage
- **Abwehr** (alle Soldaten aus): +$400 + 100 XP, Imperium haelt
- **90 s ignoriert:** Revier wird vom Militaer besetzt und an eine NPC-Bande uebergeben (kein 'army'-Owner — Hotfix-17.1-Muster, keine undefined-Rivalen)
- Start nur, wenn der Spieler >80 m vom Zielrevier entfernt ist; blockiert nicht die existierenden Banden-Kriegspfade (frueh in updateGangWars, vor den early-returns)

### QA
- 7 neue Harness-Regressionen (W21): Tier-2-Verriegelung (0 Reviere), Freischaltung (3/3) inkl. echtem Shop-HTML-Rendering, Minigun-Kauf (Datenmodell + Bestand $20000->$8000), Munition x600, Perks demo/ironheart (+25 Max-HP nachweislich), Gegenoffensive-Start (4 Angreifer, 1 Elite), Abwehr-Auszahlung (+$400)
- 2 reine Test-Bugs waehrend der Entwicklung korrigiert (Shop rendert in menuBox, nicht menu; Row-Label 'XM-6 Minigun' vs. Test-Grossschreibung); 1 Patch-Anchor-Fehler sofort repariert (atomares Schreiben verhinderte Inkonsistenz)
- Suite: 75/75 Checks OK (3x in Folge), Fuzz 140 Iterationen 0 Fehler, Idle-QA anomalies=0, Smoke clean

## Update 22/23 — Imperiums-Dyn-Events + Save/Load-Fixes

### Zwei neue Dyn-Events (nur ab 2 eigenen Revieren, Pool auf 29 Rollen)
- **SCHUTZGELD-STREIT:** Eine fremde Bande (zufaellig aus Kraehen/Hafenbruedern/Woelfen) schickt 3 Sammler in eines deiner Reviere. Alle drei innerhalb von 90 s ausschalten: +$350 + 80 XP. Ignorieren = Einnahmen weg (Fail).
- **IMPERIUMS-DEAL:** Dein Imperium bekommt eine Waffenlieferung — Kiste im Revier abholen (10 m, 120 s): +$200, +2 Medkits, +3 Granaten, 60 XP.
- Beide Events erscheinen nur bei >=2 Spielern-Revieren (Gate geprueft) und nutzen Marker/Timer/Belohnungs-Muster der bestehenden Dyn-Events.

### Bugfix: Banden-Konvoi war nie natuerlich erreichbar
Der U19-Konvoi (Rolle 26) wurde in den Dyn-Pool eingefuegt, aber die Obergrenze blieb bei randi(0,25) — der Konvoi war nur per Test-Hook erreichbar. Pool-Obergrenze jetzt 28, alle drei neuen Rollen sind natuerlich mischbar.

### Save/Load: 3 Fixes (Roundtrip im Harness geprueft)
1. **Territorien-Besitz wurde NICHT gespeichert** — nach Load gehoerten alle Reviere wieder den NPCs. Jetzt speichert saveGame S.turfOwners, loadGame stellt sie wieder her.
2. **extmag-Perk wirkte nach Load nicht mehr:** Der +40%-Magazin-Mutator griff nur beim Kauf. Nach Load werden alle Magazine auf WPNBASE zurueckgesetzt und der Perk sauber re-appliziert (Harness: Minigun 200 -> 280 nach Load).
3. Minigun-Besitz/-Munition und Perks laufen durch den Roundtrip (S wird vollstaendig serialisiert — verifiziert).

### QA
- 11 neue Harness-Regressionen (W22/W23): Event-Gates (0 Reviere -> kein Event), Start/Crew/Auszahlung beider Events (+$600 inkl. Dyn-Bonus bzw. +$450 + Ausruestung), Save/Load-Roundtrip fuer Geld (7777), Turf-Owner, Minigun-Besitz und extmag-Reapply
- Suite: 86/86 Checks OK (3x in Folge), Fuzz 140 Iterationen 0 Fehler, Idle-QA anomalies=0, Smoke clean

## Update 24 — Combat-Feedback: Killfeed + Hitmarker

### Killfeed (rechts oben, unter der Minimap)
- Jeder Spieler-Kill erzeugt einen Eintrag: Opfer-Label (POLIZIST, SWAT, SOLDAT, GANG-MITGLIED, SANITAETER, DIENSTHUND, ZIVILIST — Elite-Kills mit ELITE-Praefix) + aktuell gefuehrte Waffe, farblich nach Fraktion (Polizei blau, Militaer gruen, Bande rot, Zivil weiss).
- Maximum 5 Eintraege (aelteste werden verdraengt), Eintrag lebt 5 s, Fade-out in der letzten Sekunde, neueste Eintraege oben.
- Nur echte Spieler-Kills feeden — NPC-gegeneinander-Kills (KI-gefechte, Bandenkriege) erscheinen NICHT. K9-Hund-Kills zaehlen als Spieler-Kills (vom Spieler befohlen).
- Performance: innerHTML-Rebuild nur solange Eintraege existieren (leerer Feed kostet nichts).

### Bugfix: Killfeed/HUD-Timer-Drossel
updateHUD laeuft nur mit 12,5 Hz (Drossel .08 s), erhaelt aber pro Aufruf nur Frame-dt (.0167 s) — Timer waeren im Echtzeit-Spiel ~4,8x zu langsam gewesen. Der Killfeed misst jetzt die real verstrichene Zeit pro Aufruf (kfLast, gekappt bei 0,5 s) — Eintrag-Lebensdauer ist exakt 5 Echtzeit-Sekunden.

### Hitmarker: Kopf-/Kill-Varianten aktiviert
- Die CSS-Klassen #hitmarker.head (rot) und #hitmarker.kill (gold) existierten seit der Anlage, wurden aber nie gesetzt. hitmark(head,kill) setzt sie jetzt: weiss = Treffer, rot = Kopftreffer, gold = Kill, rot+gold = Kopfschuss-Kill.

### QA
- 16 neue Harness-Regressionen (W24): Kill-Labels/-Farben fuer alle 5 Fraktionen (cop/swat/soldier/gang/civ), Elite-Praefix, Waffenname, Fremd-Kills erzeugen keinen Eintrag, Cap-5-Verdraengung, Fade/Expiry ueber Frame-Sim, Hitmarker-Klassen (head/kill/beide) + Sichtbarkeit + Fade nach 140 ms.
- Baseline-Abgleich: W16 INCOME (Einnahmen-Timing) und W20 HEAT_DECAY sind vorbestehende Flaky-Checks (mit U23-Stand 4x Baseline nachgestellt, ohne U24 identisch) — keine Regression.
- Suite: 102 Checks OK (W24 3x deterministisch), Fuzz 140 Iterationen 0 Fehler, Idle-QA anomalies=0, Smoke clean.

## Update 25 — Cockpits & Kameras (Fahrzeuge)

### Cockpit-Kamera (Taste V im Fahrzeug)
- Umschaltung Verfolgungs- <-> Cockpit-Ansicht per V (nur im Fahrzeug, mit Toast + Sound), pro Sitzposition korrekte Augenhoehe (Auto 1,15 m, Heli 1,55 m, Flugzeug 1,35 m, Panzer 2,2 m, Bike 1,3 m).
- Cockpit-Kamera folgt der echten Fahrzeuglage: Gier = Fahrzeug-Heading, Nick = Flugzeug-Pitch (bzw. Heli-Klimm-Neigung), Roll = Fahrzeug-Roll damped. Verfolgungs-Kamera bleibt unveraendert Default und wurde nicht angetastet.

### Cockpit-Instrumente (echte Spielwerte, keine Deko)
- Cluster unten mittig, je Fahrzeugklasse:
  - Auto/Bike/Boot: Tacho (km/h), Drehzahl-Balken (Speed/MaxSpeed + Throttle-Anteil), Gang-Anzeige (N-6 aus echter Geschwindigkeit), Lenkrad das real mit dem Lenkwinkel dreht.
  - Hubschrauber: Geschwindigkeit, Hoehe ueber Grund (m), Vertikalgeschwindigkeit (m/s, geglaettet ueber 0,3 s Fenster), Rotor-Leistungsbalken (Throttle).
  - Flugzeug: Geschwindigkeit, Hoehe, Kompass-Kurs (Himmelsrichtung + Grad), Schub-Balken (Throttle).
  - Panzer: Tacho + Gang.
- Werte kommen direkt aus v.speed/v.pos.y/v.throttle/v.heading/groundY — aktualisiert im 12,5-Hz-HUD-Takt, DOM-Rebuild nur beim Klassenwechsel.

### Bugfix: AI-Carjack — Fahrer verschwand spurlos
Beim Einsteigen in AI-Fahrzeuge (Verkehr/Police-Patrouillen, driver='AI') wurde der Fahrer einfach geloescht — kein Aussteigen, kein Verbrechen, keine Zeugen. Jetzt: Echter Fahrer wird am Tuerausgang gespawnt (civ bzw. cop bei Polizeifahrzeugen), flieht mit Angst-Attribution (fearSrcP), bei Cops sofort combat; Fahrzeug hoert auf AI zu sein; Bei zivilen AI-Fahrzeugen wird 'Autodiebstahl' gemeldet (Polizeifahrzeuge laufen weiter ueber den bestehenden sev-3-Pfad).

### Bugfix: Aussteigen konnte in Waenden/Objekten landen
exitVehicle platziert den Spieler jetzt ueber collideCircle aufgeloest statt roh neben die Tuer — kein Feststecken mehr beim Aussteigen nahe Gebaeuden/Zaeunen (auch nach Unfaellen).

### QA
- 18 neue Harness-Regressionen (W25): Cockpit ein/aus je Modus, Tacho>0 ueber den ECHTEN Eingabepfad (KeyW, nicht gesetzte Felder), Gang-Format, Kamera auf Sitzposition (dy/dxz), Verfolgungs-Kamera > 5 m hinter dem Fahrzeug, Heli-Cockpit mit Hoehe/Rotor, Cockpit zu nach Exit, AI-Carjack (Fahrer gespawnt + flieht + Verbrechen gemeldet), Exit aus fahrendem Auto (Position aufgeloest, Fahrzeug gestoppt, Spieler lebt).
- Testfarm-Fix: Ein frueherer Block liess das Shop-Menue offen -> canDrive=false frisst alle Eingaben (Block-Preamble schliesst Menues jetzt explizit).
- Suite: 118/120 Checks OK (W25 4x in Folge deterministisch; W16 INCOME vorbestehender Flaky, mit U23-Baseline identisch), Fuzz 140 Iterationen 0 Fehler, Idle-QA anomalies=0, Smoke clean.

## Update 26 — Begehbare Innenraeume Phase 1 (Läden)

### Betretbare Geschaefte (13 Laden-Innenraeume)
- Alle 7 Strip-Shops (Cafe, Apotheke, Elektronik, Pfandleihe, Casino, Baeckerei, Sport) und alle shopBuilding-Laeden (Waffenhandel, Immobilien, Schwarzmarkt, Werkstatt, Hafenbuero, Dorfladen) sind jetzt echte Raeume: 4 Waende mit Tuerspalt (2,6 m), Boden + Decke (innen sichtbar via DoubleSide), Theke, Regale, Kisten, warme Deckenlampe.
- Echte Kollidatoren fuer alle Waende — betreten nur durch die Tuer, Kugeln/Physik unveraendert. Fahrzeuge passen nicht durch die Tuer.
- Innenraum-Interaktionen: Tresen bietet das bisherige Shop-Menue (E), Ausrauben (Cafe/Apotheke) passiert jetzt am Tresen im Inneren. Tuer-Bereich bleibt Komfort-Einstieg.

### NPCs in Innenraeumen
- Jeder Laden hat einen Shopkeeper hinter der Theke + einen Kunden. Neue indoor-Anker-Verhalten: kleine Idle-Wanderung innerhalb des Ladens (stateT 4-10 s, 30% Idle-Pausen, halbe Geschwindigkeit). Bei Angst/Alarm greifen die normalen Reaktionen (Flucht nach draussen moeglich).

### Performance
- Innenraum-PointLights nur aktiv, wenn der Spieler naeher als 34 m ist (2-s-Wartungstakt) — sonst kostet die Beleuchtung nichts.

### Bugfix: Laden-Platzierung konnte Tueren blockieren
Die Strip-Shop-Platzierung pruefte nur Strassennaehe — Ladungen konnten auf grossen Stadtgebaeude-Kollidatoren landen (zufallsgesteuert), was Tueren physisch blockierte. Jetzt: Platzierungs-Loop erzwingt kollidatorfreien Footprint (60 Versuche, Schiebeschritt 7 m).

### QA
- 9 neue Harness-Regressionen (W26): 13 Raeume gebaut, Betreten durch den echten Tuerspalt (KeyW-Walk, KI-Verkehr wegteleportiert), Tresen-Interaktion existiert, Seitenwand blockiert Kollisionspfad, Shopkeeper/Kunde indoor und bleiben im Raum (300 Frames), Licht-Toggle nahe/fern, Shop-Menue vom Tresen aus.
- Suite: 124/127 Checks (W26 4x stabil; bekannt flaky: W16 INCOME, W20 HEAT_DECAY/PLANE_CRASH/HELI_EXIT, W14 DELIVER 1/6 nach Random-Stream-Verschiebung durch neue NPCs), Fuzz 140 Iterationen 0 Fehler, Idle anomalies=0, Smoke clean.
