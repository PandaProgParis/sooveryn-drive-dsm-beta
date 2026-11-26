# Sooveryn Drive — beta

Source de paquets Synology et flux de mises à jour de la beta de Sooveryn Drive.

## Installer sur un NAS Synology (DSM 7, processeur x86_64)

Centre de paquets > Paramètres > Sources de paquets > Ajouter :

- Nom : `Sooveryn Drive beta`
- Emplacement : `https://pandaprogparis.github.io/sooveryn-drive-dsm-beta/catalogue.json`

Sooveryn Drive apparaît ensuite dans l'onglet Communauté, et ses mises à jour dans le Centre de paquets.
À chaque consultation, le Centre de paquets envoie à GitHub le modèle du NAS, la version du DSM, la langue et le fuseau horaire.

## Contenu

- `catalogue.json` : catalogue lu par le Centre de paquets (`index.html` en est une copie, gardée pour les sources déjà ajoutées).
- `windows.json` et `windows.json.sig` : dernière version de l'appli Windows, signée en Ed25519.
- Les paquets et installeurs sont dans les [Releases](https://github.com/PandaProgParis/sooveryn-drive-dsm-beta/releases).
