# Réglages X-T5

Assistant d'exposition pour le Fujifilm X-T5. Choisissez une scène, la lumière et votre objectif : l'application calcule la focale, l'ouverture, la vitesse et les ISO, puis indique où tourner chaque molette du boîtier.

## Utilisation

Ouvrez `index.html` dans un navigateur (ordinateur ou téléphone). Aucune installation ni serveur nécessaire.

Pour l'avoir en ligne : **Settings → Pages → Source : Deploy from a branch → `main` / `(root)`**. L'application sera alors disponible à `https://victor906.github.io/xt5-settings/`.

## Fonctionnalités

- Interface épurée en noir et blanc, une seule colonne, pensée pour le téléphone.
- Quatre valeurs en grand : ouverture, vitesse, ISO, focale.
- 11 scènes : portrait, paysage, rue, sport, enfants, oiseaux, macro, nuit, concert, pose longue, étoiles.
- 10 lumières types, objectifs XF/XC courants, main levée ou trépied.
- Instructions molette par molette pour le X-T5.
- Détails repliés : mise au point, simulation de film, plage dynamique, balance des blancs, conseils.

## Limites

- L'application ne pilote pas l'appareil : réglez les molettes en suivant les indications. Pour déclencher à distance, utilisez l'application Fujifilm XApp.
- Les valeurs partent de niveaux de lumière types, pas d'une mesure réelle : vérifiez l'histogramme et ajustez avec la molette de correction.
- Hypothèses de calcul : capteur APS-C (×1,5), ISO de base 125, limite à main levée prudente (3 IL de marge grâce à la stabilisation).
