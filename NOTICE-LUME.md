# Fork Lume d'Open CAD Studio

Ce dépôt est un fork d'**Open CAD Studio** (https://github.com/HakanSeven12/OpenCADStudio),
distribué sous **GNU General Public License version 3** (voir `LICENSE`, inchangé).

Il sert à un **test** : afficher le CAD dans Lume CRM, environnement de staging seulement.

- Le code du CAD n'est pas modifié. La branche `lume` ajoute seulement `lume/Dockerfile`,
  `lume/Caddyfile`, `.dockerignore` et ce fichier, pour construire la version web
  (`trunk build --release --public-url /cad-app/`) et la servir comme fichiers statiques.
- Lume et le CAD restent deux programmes séparés. Lume l'affiche dans un iframe et lui
  parle par `postMessage` (mode `?embed=1` d'Open CAD Studio). Aucun code de ce dépôt
  n'entre dans le code de Lume, et l'inverse.
- Servir le bundle à un navigateur est une distribution au sens de la GPL : ce dépôt
  est public, et la page CAD de Lume affiche un lien vers lui.
