[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | **🇩🇪 Deutsch**

# ★ EditorComandi

![EditorComandi: Befehle rein, geschnittenes WAV raus](docs/screenshot-editorcomandi-de.png)

![EditorComandi-Demo: importieren, Befehle, zurücknehmen, exportieren — Schritt für Schritt](docs/demo-editorcomandi-de.gif)

Web-App, dein **befehlsbasierter Audio-Editor lokal**: Audio importieren, Befehle stapeln (Stille schneiden, normalisieren, Fades, Tempo, umkehren, Lautstärke, schneiden), Kette anhören, letzten zurücknehmen, als WAV exportieren. Alles läuft auf deinem Gerät. Läuft auf **Mac, PC, iOS und Android**. ★ BoduareLabs ©.

## Funktionen

- ⌨️ 9 stapelbare Befehle, Parameter editierbar, einzeln löschen + letzten zurücknehmen
- ▶️ Ketten-Vorschau per Fingertipp, Offline-WAV (16-bit)
- 💾 Schnitte speichern die Liste (Audio wird neu gewählt, nie gespeichert), CSV, Suche
- 🌐 5 UI-Sprachen, keine Abhängigkeiten, installierbar, 100 % offline

## Schnellstart

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-EditorComandi.git
cd BoduareLabs-NEW-EditorComandi
```

1. Öffne `index.html` (oder `python3 server.py`).
2. + Werkbank: Audio importieren, Befehle stapeln.
3. Vorschau, Speichern, als WAV exportieren.

## Datenschutz

Alles bleibt auf deinem Gerät (localStorage für Befehle; Audio wird nie hochgeladen oder gespeichert). Die interne Dokumentation ist auf Italienisch.

## Monterey auf Mac Pro 2013 (Trashcan): TIPPS und WORKAROUNDS

Gedacht für diesen Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-Kern-Xeon, 64 GB RAM, doppelte AMD FirePro D500 — mit macOS Monterey (12.x)**, dem letzten offiziellen macOS für dieses Gerät. Catalina wird weiterhin unterstützt: unten zusätzliche Hinweise für Monterey.

- **Browser**: Auf Monterey aktuelles Chrome oder Firefox (Safari 16 reicht für Basics; Mikro und Diktat laufen auf Chrome am besten). Alles läuft lokal: `index.html` öffnen oder `python3 server.py 808X`, dann http://localhost:808X.
- **Mikrofon**: Im Browser in Systemeinstellungen → Datenschutz & Sicherheit erlauben; Diktat nutzt die Browser-Stimme.
- **Installierbar und offline**: Auf iPhone/Android Teilen → Zum Home-Bildschirm; auf Mac/PC als Offline-Seite. Kein Konto, keine Cloud.
- **WORKAROUND Ports**: Falls der Port belegt ist, ändern (`python3 server.py 8085`) oder die andere App schließen — der Trashcan Pack nutzt 8081–8098.

## Lizenz

**MIT © 2026 BoduareLabs** — vollständiger Text in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
