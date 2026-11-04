# Gehirnerschütterung – SG DarmMaGie

Browser-Werkzeug zum Erkennen von Gehirnerschütterungen und zur Begleitung des stufenweisen Wiedereinstiegs (Graduated Return to Play). Kein Diagnoseinstrument.

- **Akut-Check:** Spielfeldrand, für Trainer:innen und Mitspielerinnen. Speichert nichts.
- **Mein Verlauf:** tägliches Symptomtagebuch der Spielerin, nur lokal im Browser ihres Geräts gespeichert.
- **Ergebnis teilen:** ausschließlich als kopierbarer Text (nur Ergebnis, Stufe, Termine).

Grundlagen: World Rugby Concussion Guidance (08/2024), Rugby Deutschland „Kopfsache“ (2024), RFU HEADCASE (09/2023), CRT6 (2023). Bei abweichenden Vorgaben gilt die strengere.

---

## 1. Einrichtung auf GitHub Pages (einmalig, ca. 10 Minuten)

1. Auf github.com anmelden → oben rechts **„+“ → „New repository“**.
2. Name, z. B. `gehirnerschuetterung` · Sichtbarkeit **Public** (bei kostenlosem Konto für Pages erforderlich; das Repository enthält nur Code, keine Daten) · **„Create repository“**.
3. Im neuen Repository: **„uploading an existing file“** bzw. **„Add file → Upload files“** → `index.html` und `README.md` hineinziehen → **„Commit changes“**.
   - Wichtig: Die Datei muss exakt `index.html` heißen und im obersten Ordner liegen.
4. **Settings → Pages** (linke Leiste).
5. Unter **„Build and deployment“**: Source **„Deploy from a branch“**, Branch **`main`**, Ordner **`/ (root)`** → **„Save“**.
6. 1–3 Minuten warten, Seite neu laden. Oben erscheint der Link:
   `https://<dein-github-name>.github.io/gehirnerschuetterung/`

## 2. Test vor dem Rollout

Auf mindestens einem iPhone und einem Android-Gerät prüfen:

- [ ] Seite öffnet sich, Darstellung lesbar
- [ ] Akut-Check: einmal ohne Auswahl, einmal mit Symptom, einmal mit Warnzeichen auswerten
- [ ] „Text kopieren“ → Text in WhatsApp einfügen
- [ ] Mein Verlauf: Testverlauf starten, Check-in speichern, Seite schließen und neu öffnen (Daten noch da?)
- [ ] Testverlauf über „Verlauf löschen“ entfernen
- [ ] Notruf-Links (112/116117) öffnen das Telefon – nicht anrufen

Hinweis: Im privaten Modus des Browsers wird der Verlauf nicht dauerhaft gespeichert.

## 3. Einbindung in WhatsApp

1. WhatsApp-Gruppe öffnen → Gruppenname antippen → **Beschreibung bearbeiten** (Admin-Rechte nötig).
2. Text einfügen, z. B.:

   > 🧠 Gehirnerschütterung – Akut-Check & Wiedereinstieg: https://<dein-github-name>.github.io/gehirnerschuetterung/
   > Im Zweifel: raus! Notruf 112.

3. Optional: Nachricht mit dem Link in der Gruppe **anpinnen**.

## 4. Rollout im Team

- **Kurzvorstellung im Training (5–10 Minuten):** Akut-Check einmal gemeinsam durchklicken; Grundsatz „Im Zweifel raus – heute kein Wiedereinstieg“.
- **Klare Botschaften:**
  - Das Werkzeug ersetzt keine ärztliche Untersuchung.
  - „Mein Verlauf“ nur auf dem **eigenen** Handy starten, nie auf dem Handy der Trainerin oder einer Mitspielerin.
  - Täglich eintragen, ehrlich bewerten.
  - Trainer:innen erhalten nur den kopierten Ergebnistext, keine Beschwerdedaten.
- **Empfehlung für Spielerinnen:** Link auf den Startbildschirm legen
  - iPhone (Safari): Teilen → „Zum Home-Bildschirm“
  - Android (Chrome): Menü ⋮ → „Zum Startbildschirm hinzufügen“
- **Ergänzend:** CRT6 (deutsch) ausgedruckt in die Sanitätstasche; Link ist auf der Seite unter „Wissenswertes“.
- **Ablauf festlegen:** Wer am Spielfeldrand den Akut-Check durchführt und wer entscheidet, ob eine Spielerin entfernt wird (Grundsatz: jede:r darf und soll melden).

## 5. Pflege und Updates

- Änderungen: im Repository auf `index.html` klicken → Stift-Symbol → bearbeiten → **„Commit changes“**. Nach 1–3 Minuten online.
- Gespeicherte Verläufe der Spielerinnen bleiben bei Updates erhalten, solange GitHub-Name und Speicherschlüssel (`KEY` im Code) unverändert bleiben.
- Versionsstand im Code anpassen: `var VERSION = 'Stand 11/2026';`
- Regelmäßig prüfen, ob World Rugby oder Rugby Deutschland neue Vorgaben veröffentlicht haben (mind. einmal pro Saison).

## 6. Rechtliche Hinweise (bitte selbst prüfen)

- Die Seite fragt keine personenbezogenen Daten ab und überträgt keine Daten. GitHub verarbeitet als Hoster technisch bedingt Zugriffsdaten (z. B. IP-Adresse); ein Hinweis steht unter „Wissenswertes & Datenschutz“.
- Ob für die Seite ein Impressum erforderlich ist, hängt von der Einordnung ab (z. B. Vereinsangebot). Im Zweifel Vereinsvorstand oder Landesverband fragen.
- Die Inhalte sind eigenständig formuliert; CRT6 und SCAT6 werden nicht nachgebildet, sondern verlinkt.

## Stufenplan (Kurzfassung)

| Stufe | Inhalt | Frühestens | Voraussetzung |
|---|---|---|---|
| 0 | Ruhe | Tag 0 | – |
| 1 | Alltag | Tag 1 | 24 Std. Ruhe |
| 2 | Leichtes Ausdauertraining | Tag 2 | keine deutliche Zunahme der Beschwerden |
| 3 | Individuelles Lauf-/Techniktraining | Tag 8 | wie Stufe 2 |
| 4 | Mannschaftstraining ohne Kontakt | Tag 15 | 24 Std. beschwerdefrei |
| 5 | Kontakttraining | Tag 18 | 14 Tage beschwerdefrei, ärztlich abgeklärt, Arbeit/Ausbildung voll aufgenommen |
| 6 | Spiel | Tag 21 | weiterhin beschwerdefrei |

Verletzungstag = Tag 0 · jede Stufe mind. 24 Std. · Stufe 1–3 symptomgeleitet (leichte, kurze Zunahme erlaubt) · Beschwerden ab Stufe 4 → zurück auf Stufe 3 · Weitere Gehirnerschütterung in den letzten 3 Monaten: Kontakt frühestens Tag 42 · zwei oder mehr in 12 Monaten: Kontakt frühestens Tag 90.
