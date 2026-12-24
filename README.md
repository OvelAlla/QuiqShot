<div align="center">
  <img src="assets/logo.svg" alt="QuiqShot Logo" width="84" height="84" />
  <h1>QuiqShot</h1>
  <p><strong>Eigenständiges YouTube-to-Shorts &amp; Long-Video Untertitel-Studio für Creator</strong></p>

  <p>
    <a href="https://github.com/OvelAlla/QuiqShot/releases/latest">
      <img src="https://img.shields.io/badge/Download-QuiqShot%20v1.3.0%20(.exe)-6C5CE7?style=for-the-badge&logo=windows" alt="Download QuiqShot" />
    </a>
    <img src="https://img.shields.io/badge/GPU-NVIDIA%20CUDA%20%26%20NVENC-10B981?style=for-the-badge&logo=nvidia" alt="NVIDIA GPU" />
    <img src="https://img.shields.io/badge/Plattform-Windows%2010%2F11-00D2D3?style=for-the-badge" alt="Windows" />
  </p>

  <p>
    Schneide aus langen Gaming-, Tutorial- oder Stream-Videos vollautomatisch fertige <strong>9:16-Shorts</strong> mit animierten Untertiteln, individuellem <strong>SEO-Paket</strong>, eigenem Logo, <strong>Live-Trends</strong> und <strong>Fachbegriff-Glossar</strong> – komplett lokal als eigenständige Desktop-App ohne Konsolenfenster.
  </p>
</div>

---

## Highlights & Funktionen

### 1. Landingpage, Live SEO-Engine & Eigenständige Desktop-App
* **Interaktive Startseite:** Alle 11 App-Bereiche als animierte Kacheln auf einen Blick – inklusive direkter Schnellstart-Anleitung und Tipps darunter.
* **Eigenständiges Programmfenster:** Startet direkt als native Desktop-App (`pywebview`) ohne störendes DOS-/PowerShell-Fenster.
* **Permanenter `LIVE SEO-ENGINE`-Header & Matrix-Hintergrund:** Animierter SEO-Ticker über alle Tabs hinweg plus dezenter Matrix-Code-Hintergrund.

---

### 2. JDownloader-Style YouTube LinkGrabber & Ordner-Batch
* **YouTube LinkGrabber (`🔍 Link prüfen`):** Liest vor dem Download sofort Thumbnail, Videotitel, Kanal, Dauer und verfügbare Qualitäten (`2160p`, `1440p`, `1080p`, `720p`, `480p`, Beste Qualität) aus.
* **Multi-Client-Fallback & `cookies.txt`:** Wechselt automatisch zwischen `default`, `android_vr`, `tv` und `web` (inkl. EJS-Support) und unterstützt `cookies.txt`-Import für geöffnete Browser unter Windows.
* **Ordner (Batch):** Wähle einen ganzen Ordner voller Videos – QuiqShot legt für jede Datei automatisch ein Projekt an und verarbeitet alle Aufträge nacheinander (inkl. Live-Restzeit-Timer).

---

### 3. Studio & Editor (9:16 Shorts)
![Studio & Editor](assets/studio-editor.jpg)
* **Interaktiver Clip-Schieberegler & Roh-Vorschau:** Start- und Endpunkt jedes Clips lassen sich per Dual-Range-Timeline-Slider und `-1s` / `+1s`-Buttons präzise anpassen – inklusive **`▶ Roh`**-Vorschau vor dem Rendern.
* **Automatische Highlight-Erkennung:** Findet per **Gemini API**, lokalem **Ollama** oder integrierter **Offline-Heuristik** die besten Clip-Stellen (inkl. Viral-Score, Hook-Begründung & Kapitel-Timeline).
* **4 Video-Layouts:** `16:9 Gameplay + Blur-Hintergrund`, `16:9 Vollbild +50% Zoom + Blur`, `9:16 Vollbild-Zoom` und `Splitscreen (Facecam + Gameplay)`.
* **Logo / Wasserzeichen-Slot:** Eigenes PNG/WebP-Logo hochladen, Größe & Deckkraft einstellen und frei per Drag & Drop im 9:16-Bild platzieren.
* **Animierte Untertitel:** 5 Animationen (`Hormozi Pop`, `Pop & Bounce`, `Karaoke Glow`, `Box-Hintergrund`, `1-Wort Punch`), **10 Schriftarten inkl. Russo One**, frei ziehbare Y-Position und automatischer Textbreiten-Umbruch.
* **Hybride Sprecher-Erkennung:** Unterscheidet automatisch **Spieler (Fett)** und **Ingame-NPCs (*Kursiv*)** anhand von Akustik-Profil + Kontext.

---

### 4. Schlagwörter & Transkript-Korrektur
* **Whisper-Fachbegriffe (`hotwords` & `initial_prompt`):** Trage spiel- oder themenspezifische Wörter (z. B. *Nyx, Pyro, Stanton, MicroTech* + Star Citizen Preset) ein, damit Whisper sie direkt richtig erkennt.
* **Automatische Ersetzungs-Regeln (`Nüx → Nyx`):** Korrigiert falsch erkannte Ausdrücke automatisch im Transkript und in allen animierten Untertiteln – auch nachträglich per Klick auf bereits fertige Projekte.

---

### 5. Aktuell Trending (Live-Daten) & Titel-SEO
* **🔥 Aktuell Trending:** Ruft live aktuelle YouTube-Trends, Google Trends (`DE` / `US`) und meistgesuchte YouTube-Suchphrasen ab und liefert sofort kopierbare **Schlagwörter, `#Hashtags` und Videotags** (inkl. Themen-/Spiel-Filter).
* **Upload Ready Set pro Clip:** Nach jedem Render entsteht automatisch ein individueller, klickstarker **Videotitel**, eine **SEO-Beschreibung**, **Hashtags** und **YouTube-Videotags** – abgestimmt auf Spiel, Format und das jeweilige Clip-Transkript.
* **Eigener Tab „Titel & SEO“:** Generiert pro Projekt 5 Titel-Varianten, Beschreibung, Hashtags & Videotags mit 1-Klick-Kopierbuttons.

---

### 6. Long-Video Untertitel & SEO-Börsenprognose
* Brennt animierte Untertitel in **Originalauflösung (16:9)** per NVIDIA NVENC in komplette Long-Videos ein.
* Inklusive **16:9-Live-Vorschau** auf dem echten Video-Frame und einem **SEO-Prognosediagramm im Börsen-Stil** (`QUIQ:SEO`).

---

### 7. PC-Check, Live Auto-Updater & Diagnose-Logs
![PC-Check & System-Tier-Liste](assets/pc-check.jpg)
* **Hardware-Scanner & 10-Stufen Tier-Liste:** Prüft GPU, VRAM, CUDA, NVENC, CPU, RAM, Speicherplatz und lokale Tools – inklusive konkreter Lösungsvorschläge bei Engpässen.
* **GitHub Auto-Updater mit Live-Popup:** Prüft per Klick auf **Check for Update** direkt auf `OvelAlla/QuiqShot` und zeigt während eines Updates oben rechts ein Live-Popup mit Prozent, `MB/s`, Restzeit (`ETA`) und Installationsstatus.
* **Automatisches Log-System (`logs/quiqshot.log`):** Erfasst Fehler und Abstürze automatisch – mit 1-Klick-Buttons für **Log herunterladen** und **Auf GitHub melden**.

---

### 8. Minigames, Upload-Planer, Accounts & Tutorial
![Tutorial & Anleitung](assets/tutorial.jpg)
* **🕹️ Minigames (Arcade):** Spielbare Render-Pause mit **Snake (WASD)**, **Tetris** und **Space Invaders** inkl. Highscore-Speicherung.
* **📅 Upload-Planer & 🔗 Accounts:** OAuth 2.0 Anbindung für YouTube Shorts & TikTok (Kalender aktuell *In Entwicklung*).

---

## Schnellstart (Windows `.exe`)

1. Lade unter [**Releases**](https://github.com/OvelAlla/QuiqShot/releases/latest) die Datei **`QuiqShot-v1.3.0-win64.zip`** herunter.
2. Entpacke das ZIP-Archiv in einen beliebigen Ordner.
3. Starte **`QuiqShot.exe`** per Doppelklick *(FFmpeg, Whisper & CUDA-Bibliotheken sind bereits enthalten)*.
4. QuiqShot öffnet sich direkt in seinem eigenen Programmfenster.

---

## Mitwirkende, Ideen-Geber & Beta-Tester

Ein großes Dankeschön an alle, die mit Ideen, Feedback und intensiven Tests geholfen haben, QuiqShot besser zu machen:

| Unterstützer | Rolle | Kanal / Link |
| :--- | :--- | :--- |
| **🏆 Simon-Lee-DE** | **TOP-Unterstützer, Ideen-Geber & Beta-Tester** | [![Twitch](https://img.shields.io/badge/Twitch-simon__lee__de-9146FF?style=flat-square&logo=twitch&logoColor=white)](https://www.twitch.tv/simon_lee_de) |

---

<div align="center">
  <sub>created by <a href="https://www.youtube.com/@Quiqaerospace">Quiq</a></sub>
</div>

