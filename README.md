# 🎵 Ma Musique — PWA

Application de playlists musicales installable sur Android (et ordinateur).

Site en ligne : https://philhiphop.github.io/playlist/

## Contenu

| Fichier | Rôle |
|---|---|
| `index.html` | L'application complète (interface + logique, autonome) |
| `manifest.json` | Manifeste PWA (nom, icône, mode standalone) |
| `sw.js` | Service worker : permet le fonctionnement hors ligne |
| `icon.svg` | Icône vectorielle de l'app |
| `README.md` | Ce fichier |

## Fonctionnalités

- Créer, renommer, supprimer plusieurs playlists
- Ajouter des titres : fichier audio local (MP3, WAV, OGG…) ou titre + artiste + URL
- Lecteur intégré : play/pause, précédent/suivant, barre de progression, lecture automatique enchaînée
- Partager une playlist (partage natif Android ou presse-papiers)
- Exporter / importer une playlist en JSON
- Sauvegarde automatique sur l'appareil (localStorage)

## Installation sur Android

1. Vérifie que GitHub Pages est activé : **Settings → Pages**, branche `main`, dossier `/ (root)`.
2. Ouvre `https://philhiphop.github.io/playlist/` dans **Chrome** sur ton téléphone.
3. Menu Chrome (⋮) → **Ajouter à l'écran d'accueil** (ou bandeau « Installer l'application »).
4. L'app apparaît avec son icône, plein écran, et fonctionne hors ligne.

## Limites connues

- Les playlists sont enregistrées **par appareil** (pas de synchronisation entre plusieurs appareils).
- Les fichiers audio locaux doivent être réajoutés à chaque session (limite de sécurité des navigateurs). Les titres ajoutés par URL, eux, sont conservés.
- Pour un transfert entre appareils, utilise l'export JSON (les titres avec URL sont réimportables).
