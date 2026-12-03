# Réglages X-T5

Assistant d'exposition pour le Fujifilm X-T5. Choisissez une scène, la lumière et votre objectif : l'application calcule la focale, l'ouverture, la vitesse et les ISO, puis indique où tourner chaque molette du boîtier.

## Utilisation

Ouvrez `index.html` dans un navigateur (ordinateur ou téléphone). Aucune installation ni serveur nécessaire.

Pour l'avoir en ligne : **Settings → Pages → Source : Deploy from a branch → `main` / `(root)`**. L'application sera alors disponible à `https://victor906.github.io/xt5-settings/`.

## Sur l'écran d'accueil

Une fois l'application en ligne, ouvrez-la sur le téléphone puis :
- **iPhone (Safari)** : bouton Partager › « Sur l'écran d'accueil ».
- **Android (Chrome)** : menu ⋮ › « Ajouter à l'écran d'accueil ».

L'icône (molette blanche sur fond noir) et le nom « X-T5 » apparaissent, et l'application s'ouvre en plein écran.

## Fonctionnalités

- Le dessus de l'appareil vu d'en haut, en noir et blanc : molette ISO, molette des vitesses, molette de correction, molette arrière, bagues de diaphragme et de zoom.
- Les molettes se manipulent : glisser pour tourner, toucher une valeur pour l'amener sous le repère, molette de souris ou flèches du clavier.
- Un point blanc marque la valeur conseillée sur chaque molette ; « Réglages conseillés » remet tout en place.
- Posemètre de −3 à +3 IL qui réagit aux molettes, avec alertes (flou de bougé, bruit, diffraction).
- 12 scènes, 11 lumières types, objectifs XF/XC courants, main levée ou trépied.
- Scène « Studio produit » pour livres et boîtes avec deux boîtes à lumière et fond coloré : distance de 5 cm à 1,5 m, profondeur de champ, alerte de distance minimale de mise au point, conseils d'éclairage et de balance des blancs.
- Section « Mise au point » propre au X-T5 pour chaque scène : position du sélecteur S/C/M, mode et zone AF, détection de sujet, réglage AF-C personnalisé, et une liste d'actions à cocher avec l'explication de chacune.
- « Analyser une photo » : lit les réglages enregistrés dans un JPEG du X-T5 (ouverture, vitesse, ISO, focale, objectif, simulation de film), place les molettes dessus et les compare aux conseils de la scène. Tout se fait sur le téléphone, rien n'est envoyé.
- Rendu « Classique · retouche Lightroom » par défaut : RAW + JPEG, Provia neutre sans effets, DR100 ; le rendu Fujifilm se retrouve dans Lightroom avec les profils Camera Matching. Option « Simulations Fujifilm » pour appliquer les simulations à la prise de vue.
- Conseils de retouche Lightroom avec l'analyse de photo, calculés sur les pixels de l'image : profil, exposition, hautes lumières, ombres, blancs et noirs, température et teinte, vibrance, bruit, netteté, masques selon la scène, corrections de l'objectif.
- Détails repliés : mise au point, simulation de film, plage dynamique, balance des blancs, conseils.

## Limites

- L'application ne pilote pas l'appareil : réglez les molettes en suivant les indications. Pour déclencher à distance, utilisez l'application Fujifilm XApp.
- Les valeurs partent de niveaux de lumière types, pas d'une mesure réelle : vérifiez l'histogramme et ajustez avec la molette de correction.
- Hypothèses de calcul : capteur APS-C (×1,5), ISO de base 125, limite à main levée prudente (3 IL de marge grâce à la stabilisation).
