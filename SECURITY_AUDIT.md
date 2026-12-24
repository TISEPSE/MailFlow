# Alerte Sécurité : glib 0.18.5 → 0.20.0

## Alerte Dependabot #3
- **Package** : glib (Rust/Cargo)
- **Vulnérabilité** : GHSA-wrw7-89jp-8q8g (Unsoundness in Iterator/DoubleEndedIterator impls)
- **Sévérité** : medium
- **Fix disponible** : glib 0.20.0

## Problème
La mise à jour de glib 0.18.5 → 0.20.0 nécessite de mettre à jour l'ensemble de l'écosystème gtk-rs :
- gtk 0.18.2 verrouille glib ^0.18
- muda 0.19.3 (dépendance de tauri) nécessite gtk 0.18.2
- tauri 2.11.x n'inclut pas de support pour gtk/glib 0.20

**Solution requise** : Mettre à niveau tauri de 2.11.x à 3.0 (actuellement en alpha).

## Action requise
À valider et tester manuellement en attente de tauri v3.0 stable.
