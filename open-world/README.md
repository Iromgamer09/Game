# OPEN WORLD — Freiheitsstadt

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

## Technik
Single-File, Three.js 0.160 (Module, CDN), WebGLRenderer mit **ACES-Film-Tone-Mapping**, Himmelskuppel-Shader (Farbverlauf + Sonnenglühen), ziehende Wolken, Mond, Sterne, Schatten (2048), Terrain-Noise-Textur, animiertes Wasser, InstancedMesh für Bäume/Laternen, WebAudio-synthetisierte Sounds, Höhefeld-Terrain (180×180) mit Brücken-/Tunnel-Overrides, AABB-Kollision, raycast-basierte Ballistik.
