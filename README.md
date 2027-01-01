# 3D Room Explorer

Prototype d'exploration 3D jouable dans un navigateur mobile ou ordinateur, avec une application Android générée automatiquement.

## Jouer dans le navigateur
Active GitHub Pages dans **Settings → Pages**, sélectionne la branche `main` et le dossier `/(root)`.

## Installer sur Android
Chaque push sur `main` qui modifie le jeu ou sa configuration déclenche **Build Android APK** dans l'onglet **Actions**.

1. Ouvre l'onglet **Actions** du dépôt.
2. Sélectionne le workflow **Build Android APK**.
3. Ouvre la dernière exécution terminée avec succès.
4. Dans **Artifacts**, télécharge `3d-room-explorer-android-apk`.
5. Extrais le ZIP et installe `app-debug.apk` sur ton téléphone. Autorise l'installation depuis cette source si Android le demande.

Tu peux aussi lancer la compilation manuellement depuis **Actions → Build Android APK → Run workflow**.

## Commandes
- Android : joystick tactile en bas à gauche.
- Ordinateur : WASD ou flèches directionnelles.
- Approche-toi du lit ou de l'ordinateur pour afficher **INTERAGIR**.

## Technologies
HTML5, CSS, JavaScript modules, Three.js 0.160 et Capacitor 6.

## Compatibilité et réseau
L'APK utilise Android WebView et charge Three.js depuis jsDelivr. Une connexion Internet est donc nécessaire au premier chargement et pour récupérer la bibliothèque 3D. La compatibilité dépend de la version Android et de WebView installée; le projet Capacitor 6 cible Android 5.1 (API 22) et versions ultérieures.

## Performance
Ombres désactivées, géométrie légère et pixel ratio limité à 1.5 pour les téléphones modestes.

Version prototype : v0.2.0. La compilation Android est automatisée par GitHub Actions.
