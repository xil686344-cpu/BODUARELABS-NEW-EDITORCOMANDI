[🇬🇧 English](README.md) | **🇮🇹 Italiano** | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ EditorComandi

![EditorComandi: comandi dentro, WAV montato fuori](docs/screenshot-editorcomandi-it.png)

![Demo EditorComandi: importa, applica comandi, annulla, esporta — passo passo](docs/demo-editorcomandi-it.gif)

Web app, il tuo **editor audio locale a comandi**: importa un audio, impila comandi in ordine (taglia silenzi, normalizza, fade, velocità, inverti, volume, taglia), anteprima della catena, annulla l'ultimo, esporta WAV. Tutto gira sul tuo dispositivo. Gira su **Mac, PC, iOS e Android**. ★ BoduareLabs ©.

## Funzioni

- ⌨️ 9 comandi impilabili, parametri modificabili, cancella singolo + annulla ultimo
- ▶️ Anteprima catena in un tap, export WAV offline (16-bit)
- 💾 I montaggi salvano la lista comandi (l'audio si ri-collega, mai salvato), CSV, ricerca
- 🌐 5 lingue interfaccia, zero dipendenze, installabile, 100% offline

## Avvio rapido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-EditorComandi.git
cd BoduareLabs-NEW-EditorComandi
```

1. Apri `index.html` (oppure `python3 server.py`).
2. + Banco: importa l'audio, impila i comandi.
3. Anteprima, Salva, Esporta WAV.

## Privacy

Tutto resta sul tuo dispositivo (localStorage per i comandi; l'audio non viene mai caricato né salvato).

## Monterey su Mac Pro 2013 (Trashcan): TIPS e WORKAROUND

Pensato per questo Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6-core, 64 GB di RAM, doppia AMD FirePro D500 — con macOS Monterey (12.x)**, l'ultimo macOS ufficiale per questa macchina. Catalina resta supportata: sotto trovi note aggiuntive per Monterey.

- **Browser**: su Monterey usa Chrome o Firefox aggiornati (Safari 16 va bene per le funzioni base; microfono e dettatura funzionano meglio su Chrome). Tutto gira in locale: apri `index.html` oppure `python3 server.py 808X` e vai su http://localhost:808X.
- **Microfono**: concedilo al browser in Impostazioni di Sistema → Privacy e Sicurezza; la dettatura usa la voce integrata del browser.
- **Installabile e offline**: su iPhone/Android Condividi → Aggiungi a Home; su Mac/PC funziona come pagina offline. Nessun account, nessun cloud.
- **WORKAROUND porte**: se la porta è occupata cambiala (`python3 server.py 8085`) o chiudi l'altra app — il Trashcan Pack usa 8081–8098.

## Licenza

**MIT © 2026 BoduareLabs** — testo completo in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
