[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | **🇫🇷 Français** | [🇩🇪 Deutsch](README.de.md)

# ★ VoceSintesi

![VoceSintesi : script dedans, montage multivoix dehors](docs/screenshot-vocesintesi-fr.png)

![Démo VoceSintesi : blocs, voix, tout, export — pas à pas](docs/demo-vocesintesi-fr.gif)

Web app, votre **studio vocal local multivoix** : collez un script un bloc par ligne, distribuez voix, débit et ton par bloc, écoutez le montage parlé, exportez le script. Toutes les données restent sur votre appareil. Fonctionne sur **Mac, PC, iOS et Android**. ★ BoduareLabs ©.

## Fonctionnalités

- 🎙️ Scripts par blocs : une voix + débit + ton chacun, flèches pour réordonner
- 🔊 Montage parlé ▶ Tout + essais isolés, durée estimée en minutes
- 📄 Script en TXT, archive CSV, recherche plein texte
- 🌐 5 langues d’interface, zéro dépendance, installable, 100 % hors ligne

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-VoceSintesi.git
cd BoduareLabs-NEW-VoceSintesi
```

1. Ouvrez `index.html` (ou `python3 server.py`).
2. + Nouveau : collez le script, sauvegardez.
3. Dans le Studio distribuez les voix, ▶ Tout pour écouter.

## Confidentialité

Tout reste sur votre appareil (localStorage). Les voix dépendent de l’appareil ; la documentation interne est en italien.

## Monterey sur Mac Pro 2013 (Trashcan) : TIPS et SOLUTIONS

Pensé pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go de RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, le dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous des notes pour Monterey.

- **Navigateur** : sur Monterey, Chrome ou Firefox à jour (Safari 16 suffit pour la base ; micro et dictée marchent mieux sur Chrome). Tout tourne en local : ouvre `index.html` ou `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : autorise-le pour le navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'accueil ; sur Mac/PC, page hors-ligne. Sans compte, sans cloud.
- **WORKAROUND ports** : si le port est pris, change-le (`python3 server.py 8085`) ou quitte l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
