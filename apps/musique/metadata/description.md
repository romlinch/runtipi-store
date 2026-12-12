# Musique

Met les playlists Spotify d'une famille sur des lecteurs MP3 (stockage de masse USB).

- **Comptes Spotify** associés par un admin (OAuth, app Spotify en mode développement : le propriétaire doit être Premium, 5 comptes en plus de lui). Spotify ne donne le contenu que des playlists dont le compte est propriétaire.
- **Accès** : chaque personne voit les playlists des comptes qu'on lui ouvre.
- **Médiathèque** : `${ROOT_FOLDER_HOST}/media/data/music`, lue en lecture seule (tags), titres retrouvés par ISRC puis par titre, artiste et durée.
- **Titres manquants** : album retrouvé sur MusicBrainz (ISRC), ajouté et cherché dans Lidarr.
- **Lecteur** : bouton « Synchroniser » dans Chrome (File System Access) ; un dossier `Playlists/<playlist>` par playlist cochée, en MP3 (converti par ffmpeg et gardé en cache).

Le binaire (`/data/bin/musique`) et ffmpeg (`/data/bin/ffmpeg`) sont déposés dans le dossier de données par le script de déploiement du projet. Comptes : `docker exec -i <conteneur> /data/bin/musique add-user <nom> [--admin] < mot-de-passe`.
