# SOCT Monitor – versions publiées

Dépôt des versions de **SOCT Monitor** (outil Support N2 Essilor Instruments de surveillance de la base SOCT sur les PC OCT).
Il ne contient **aucun code source**, seulement les exécutables publiés.

## Contenu

- `version.json` : dernière version publiée, lue chaque nuit par SOCT Monitor pour la mise à jour automatique
  (`version`, `url` de l'exe, empreinte `sha256`).
- `versions/vX.Y/SOCTMonitor.exe` : chaque version publiée.

## Publier une nouvelle version

1. Ajouter l'exe dans `versions/vX.Y/SOCTMonitor.exe`.
2. Mettre à jour `version.json` (numéro, lien vers le nouvel exe, empreinte SHA-256 de l'exe).
3. Les PC équipés de SOCT Monitor 1.7 ou plus récent l'installent la nuit suivante
   (empreinte vérifiée, installation silencieuse, retour à la version précédente en cas d'échec).

## Installer à la main (prise en main RustDesk)

Lancer l'exe en administrateur. Installation sans fenêtre : `SOCTMonitor.exe /install /silent`.
