# Training DJ · La Guiche

Carnet d’entraînement DJ en français pour DDJ-FLX4, Serato et Rekordbox.

## Fonctions

- Séances guidées de 60, 90 ou 120 minutes avec 1 à 4 techniques choisies.
- Six exercices détaillés : BPM, boucles, EQ, transitions, préécoute et genres.
- Mise en route, minuteur avec pause, checklist et mix libre.
- Bilan par exercice : morceaux, note facultative, erreurs et prochain objectif. Corrections possibles après réécoute sans créer de doublon.
- Deux exercices suggérés à partir des 8 dernières séances, avec une explication et des choix modifiables.
- Déroulé détaillé avant le départ et rappel des dernières consignes pendant chaque exercice.
- Historique, moyennes par technique, difficultés récurrentes et objectifs hebdomadaires.
- Enregistrements : liens, commentaires horodatés, statut de réécoute et modifications.
- Sauvegarde locale automatique ; export et restauration JSON avec validation.

Aucune modification de playlist, aucune intégration automatique à Serato/Rekordbox et aucune analyse audio. Les noms de logiciels indiquent uniquement le setup utilisé. Aucun son n’est fourni ni téléchargé.

## Lancer le site

Application statique sans dépendance de production. Servir `dist/` avec un serveur HTTP, par exemple :

```sh
python3 -m http.server 8080 --directory dist
```

Puis ouvrir `http://localhost:8080`.

## Publication

Les trois fichiers `dist/index.html`, `dist/style.css` et `dist/app.js` constituent le site. Ils peuvent être servis par tout hébergeur statique. La configuration `.openai/hosting.json` concerne la publication privée avec ChatGPT Sites. Ce dépôt GitHub conserve également les sources ; un commit GitHub seul ne redéploie pas automatiquement le Site ChatGPT.

## Données et mises à jour

Clé locale : `trainingdj.v1`. Les données restent dans le navigateur, pour l’origine exacte utilisée. Elles ne sont ni stockées dans le dépôt, ni synchronisées entre appareils. Exporter régulièrement, particulièrement avant de changer d’adresse, de navigateur ou d’appareil. Les liens privés des enregistrements restent dans cette sauvegarde locale.

Conserver le format version 1 ou écrire une migration lors d’un changement de modèle. Ne jamais effacer les données à l’ouverture ou après une mise à jour. Une restauration remplace les données courantes après confirmation. Les changements dans un autre onglet bloquent les écritures jusqu’au rechargement pour éviter d’écraser cet historique.

Les minutes affichées correspondent à la durée planifiée des séances terminées, pas au temps réellement passé au contrôleur. Les notes sont personnelles et facultatives. La semaine commence le lundi, dans le fuseau de l’appareil.

## Vérification

```sh
node --check dist/app.js
node tests/data.test.cjs
```

Parcours navigateur vérifiés : création d’une séance, minuteur, bilan conservé après rechargement, progression entre étapes, fin de séance et priorités, ajout d’un set et persistance de ses notes. Également vérifiés en version 1.1 : correction d’un bilan, recalcul des suggestions, répartition dynamique des minutes et rappel d’une consigne. Les données de ces essais restent sur l’origine de prévisualisation, séparée du site publié.


## Évolution 1.1

Les suggestions utilisent les erreurs déclarées (pondérées par récence), les trois dernières notes disponibles par technique dans les huit dernières séances et la dernière consigne « à reprendre ». Sans priorité identifiée, elles privilégient une technique peu ou pas travaillée. Sans historique, elles proposent BPM et EQ. Aucune analyse audio ou inférence depuis un enregistrement externe n’est effectuée.

La correction d’un bilan conserve la date, la durée, les autres exercices, les enregistrements et la séance en cours. Les moyennes et les suggestions sont recalculées depuis les données corrigées. Le format de sauvegarde et la clé locale restent en version 1 : les exports précédents sont compatibles, sans migration destructive.
