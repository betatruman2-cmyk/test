# test

Une page, une question : « Est-ce que tu es gay ou hétéro ? ». Deux boutons, une seule réponse : la vidéo [Karine Le Marchand « Gay »](https://www.youtube.com/watch?v=VqDezTAuA70).

Site en ligne : https://betatruman2-cmyk.github.io/test/

## Fichiers

- `index.html` : la page (HTML, CSS et JavaScript dans un seul fichier).
- `bricolage-grotesque.woff2` : la police Bricolage Grotesque, sous licence libre (`bricolage-grotesque-OFL.txt`).
- `gay.mp4` (facultatif) : la vidéo, lue directement par le site.

## D'où vient la vidéo

La page choisit toute seule, à l'ouverture :

1. **`gay.mp4` est présent à côté de `index.html`** : le site lit ce fichier. La lecture part pendant le clic sur le bouton, donc elle démarre tout de suite avec le son, sur ordinateur comme sur téléphone, y compris quand la page est ouverte comme simple fichier.
2. **Sinon** : le site intègre le lecteur YouTube. Sur ordinateur, la vidéo démarre au clic. Sur téléphone, le navigateur peut exiger un toucher sur le lecteur lui-même. Ouverte comme simple fichier, la page affiche un lien vers la vidéo, car YouTube refuse la lecture hors d'un site en ligne.

Pour passer au cas 1, déposer la vidéo à la racine du dépôt sous le nom exact `gay.mp4` (format MP4, vidéo H.264 et son AAC).
