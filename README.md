**🇬🇧 English** | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ EditorComandi

![EditorComandi: commands in, edited WAV out](docs/screenshot-editorcomandi-en.png)

![EditorComandi demo: import, apply commands, undo, export — step by step](docs/demo-editorcomandi-en.gif)

Web app, your **local command-based audio editor**: import an audio, stack commands in order (trim silence, normalize, fades, speed, reverse, volume, cut), preview the chain, undo the last one, export WAV. All processing runs on your device. Runs on **Mac, PC, iOS and Android**. ★ BoduareLabs ©.

## Features

- ⌨️ 9 stackable commands, editable parameters, per-command delete + undo-last
- ▶️ One-tap chain preview, offline WAV export (16-bit)
- 💾 Edits keep the command list (audio is re-linked, never stored), CSV, search
- 🌐 5 UI languages, zero dependencies, installable, 100% offline

## Quick start

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-EditorComandi.git
cd BoduareLabs-NEW-EditorComandi
```

1. Open `index.html` (or `python3 server.py`).
2. + Bench: import audio, stack commands.
3. Preview, Save, Export WAV.

## Privacy

Everything stays on your device (localStorage for commands; audio is never uploaded or stored). Internal docs are in Italian.

## License

**MIT © 2026 BoduareLabs** — full text in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
