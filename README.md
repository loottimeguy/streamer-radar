# 📡 Live Streamer Radar (für Twitch)

**Live Streamer Radar** ist ein kostenloses, nicht-kommerzielles Community-Projekt, inspiriert vom klassischen Location-Based-Messenger *Meetro* (2005).

Das Ziel: Twitch-Streamern helfen, andere Creator in ihrer groben Umgebung zu entdecken – für spontane IRL-Collabs, Technik-Austausch oder einfach einen Kaffee im echten Leben, ohne dass der genaue Wohnort preisgegeben wird.

👉 **Live-App öffnen:** [[https://github.io](https://loottimeguy.github.io/streamer-radar/)]([https://github.io](https://loottimeguy.github.io/streamer-radar/))

---

## ✨ Hauptfunktionen

* **🎥 Nur für Twitch-Creator:** Zugang ausschließlich per offiziellem Twitch OAuth 2.0 (inklusive Anzeige des *Affiliate*- bzw. *Partner*-Status).
* **📍 Meetro-Prinzip (Fuzzy Location):** Keine Karte, keine GPS-Pins – andere Nutzer sehen ausschließlich grobe Entfernungsstufen (*Im selben Ort / Viertel (< 2,5 km)*, *Nachbarort (< 10 km)*, *In der Region (< 30 km)*).
* **🗺️ Funktioniert auch ohne GPS:** Wer am Streaming-PC sitzt oder Standortfreigaben im Browser blockiert hat, gibt einfach seine **PLZ oder seinen Ort** ein.
* **🔔 Live-Radar-Ping:** Solange der Browser-Tab offen ist, prüft die App alle 60 Sekunden im Hintergrund auf neue Streamer im Umkreis und spielt auf Wunsch einen dezenten Sonar-Ton ab.
* **💬 Direkte Vernetzung:** Gefundene Creator lassen sich per Klick auf ihrem Twitch-Kanal besuchen oder über einen optional hinterlegten **Discord-Benutzernamen** anschreiben (ohne eigenen In-App-Chat).

---

## 🔒 Sicherheit & Datenschutz (Anti-Doxxing & DSGVO)

Gerade für Streamer steht der Schutz der Privatsphäre an erster Stelle. Deshalb ist das System technisch nach dem Prinzip *Privacy by Design* (Art. 25 DSGVO) aufgebaut:

1. **Client-seitiges Koordinaten-Rauschen (Jitter):** Exakte GPS-Koordinaten verlassen niemals das Gerät des Nutzers. Bereits lokal im Browser wird ein zufälliges geografisches Rauschen (±1,2 km) addiert (bzw. bei PLZ-Eingabe nur der grobe Ortsmittelpunkt genutzt).
2. **Keine Auslieferung von Koordinaten:** Der Browser anderer Nutzer erhält zu keinem Zeitpunkt Längen- oder Breitengrade. Die Umkreissuche läuft serverseitig über eine gekapselte PostgreSQL/PostGIS-Funktion (`SECURITY DEFINER`), die ausschließlich grobe Entfernungsstufen zurückgibt.
3. **Strikte Zugriffskontrolle (RLS):** Über *Row Level Security* kann jeder eingeloggte Nutzer ausschließlich seine eigene Datenbankzeile lesen und bearbeiten. Es gibt keine Standort-Historie.
4. **Alterskonzept 18+:** Die Nutzung ist auf Volljährige (ab 18 Jahren) beschränkt (datensparsame Bestätigung vor dem Login ohne Speicherung von Ausweis- oder Geburtsdaten).
5. **Self-Service Betroffenenrechte (Art. 15 & 17 DSGVO):** Im Einstellungsmenü der App können Nutzer ihre gespeicherten Datenbank-Einträge jederzeit als JSON einsehen/herunterladen sowie ihren kompletten Account samt Auth-Daten unwiderruflich löschen.
6. **Zero-Tracking & EU-Hosting:** 0 Cookies, keine externen Tracker oder CDNs. Datenbank und Auth laufen in der EU-Region `eu-central-1` (Frankfurt am Main).

---

## 🛠️ Tech-Stack

* **Frontend:** Serverless Single-Page Web-App (HTML5, Vanilla JavaScript, eingebettetes CSS, Web Audio API) – gehostet über **GitHub Pages**.
* **Backend & Datenbank:** **Supabase** (PostgreSQL + PostGIS, Row Level Security, Twitch OAuth 2.0).
* **Geocoding:** **OpenStreetMap (Nominatim)** für optionale PLZ-/Ortssuche.

---

## ❓ Warum sehe ich noch niemanden in meiner Nähe?

Wie bei jedem Radar gilt: *Es findet nur, was auch funkt.* Wenn dein Umkreis noch leer ist, teile den Link gerne mit befreundeten Streamern aus deiner Region – je mehr Creator ihre Region eintragen, desto schneller füllt sich der Radar!
