# DartScorer Cam

Version **tablette** de [DartScorer](https://github.com/EtiennePerducat/dartscorer), avec **score automatique par caméra**. DartScorer reste la version téléphone, simple ; DartScorer Cam est celle qui en fait plus. Les deux projets sont gérés séparément (dépôt, versions, données).

Page en ligne : https://etienneperducat.github.io/dartscorer-cam/

## Score caméra (prototype) : `autoscore.html`

La tablette, posée sur un support, filme la cible avec sa caméra arrière et compte les fléchettes toute seule.

1. **Source** : caméra de la tablette, vidéo enregistrée, ou démo (cible simulée, pour essayer sans cible).
2. **Calibrer** : on fait glisser 4 poignées sur le bord extérieur du double (au milieu du 20, du 6, du 3 et du 11) jusqu'à ce que la grille dessinée épouse la cible. La calibration est gardée.
3. **Détecter** : chaque fléchette plantée est repérée, sa pointe localisée et sa valeur affichée (annonce vocale possible). Quand on retire les fléchettes, une nouvelle volée commence.
4. **Précision** : on valide chaque fléchette (✓) ou on la corrige (✗ puis toucher l'endroit réel de la pointe) ; la page calcule le taux de réussite et l'écart moyen en mm.

Installation conseillée : tablette à environ 1 m de la cible, sur le côté (30 à 45°), un peu plus bas que le centre, hors de la trajectoire des fléchettes, avec une lumière régulière.

La caméra ne marche qu'en HTTPS : utiliser la page en ligne (ou `localhost` sur un PC).

Le prototype n'est pas encore relié aux parties : il sert d'abord à mesurer la précision sur une vraie installation.

## Reste de l'appli

Le compteur complet de DartScorer (301, 501, Cricket, Horloge, 1 à 4 joueurs, profils, stats, photos, thème sombre ou clair), voir le dépôt d'origine pour le détail.

## Données

Les données restent dans le navigateur de chaque appareil, **séparées de celles de DartScorer** même sur la même tablette. Pour reprendre ses joueurs et son historique : dans DartScorer, Réglages › Exporter ; ici, Réglages › Importer (l'import fusionne, rien n'est écrasé).

## Récupérer une amélioration de DartScorer

Le dépôt d'origine est déclaré comme `upstream` (en lecture seule) :

```
git fetch upstream
git merge upstream/main
```

Tout tient dans `index.html` et `autoscore.html` (HTML, CSS et JavaScript, sans dépendance). `sw.js` et `manifest.webmanifest` servent au mode hors ligne et à l'installation.
