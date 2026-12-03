[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | **🇫🇷 Français** | [🇩🇪 Deutsch](README.de.md)

# ★ EditorComandi

![EditorComandi : commandes dedans, WAV monté dehors](docs/screenshot-editorcomandi-fr.png)

![Démo EditorComandi : importez, appliquez, annulez, exportez — pas à pas](docs/demo-editorcomandi-fr.gif)

Web app, votre **éditeur audio local à commandes** : importez un audio, empilez des commandes (couper silences, normaliser, fondus, vitesse, inverser, volume, couper), aperçu de la chaîne, annulez la dernière, exportez en WAV. Tout tourne sur votre appareil. Fonctionne sur **Mac, PC, iOS et Android**. ★ BoduareLabs ©.

## Fonctionnalités

- ⌨️ 9 commandes empilables, paramètres modifiables, suppression + annulation
- ▶️ Aperçu en un geste, WAV hors-ligne (16-bit)
- 💾 Les montages gardent la liste (l’audio se re-lie, jamais stocké), CSV, recherche
- 🌐 5 langues d’interface, zéro dépendance, installable, 100 % hors ligne

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-EditorComandi.git
cd BoduareLabs-NEW-EditorComandi
```

1. Ouvrez `index.html` (ou `python3 server.py`).
2. + Établi : importez l’audio, empilez les commandes.
3. Aperçu, Enregistrez, Exportez en WAV.

## Confidentialité

Tout reste sur votre appareil (localStorage pour les commandes ; l’audio n’est ni envoyé ni stocké). La documentation interne est en italien.

## Monterey sur Mac Pro 2013 (Trashcan) : TIPS et SOLUTIONS

Pensé pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go de RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, le dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous des notes pour Monterey.

- **Navigateur** : sur Monterey, Chrome ou Firefox à jour (Safari 16 suffit pour la base ; micro et dictée marchent mieux sur Chrome). Tout tourne en local : ouvre `index.html` ou `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : autorise-le pour le navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'accueil ; sur Mac/PC, page hors-ligne. Sans compte, sans cloud.
- **WORKAROUND ports** : si le port est pris, change-le (`python3 server.py 8085`) ou quitte l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
