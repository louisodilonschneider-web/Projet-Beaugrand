# Chrono Demi-fond · Projet Beaugrand

Application web pour mener une séquence de demi-fond en EPS, du 6e au 3e. L'enseignant l'utilise sur le terrain (tablette, téléphone ou ordinateur) pour chronométrer, noter et organiser les groupes. Les élèves s'en servent pour comprendre leur projet de course : allure, temps par tour et ponctualité.

L'application tient dans un seul fichier, `index.html`. Elle ne demande ni installation ni compte.

---

## Démarrer

1. Ouvrir `index.html` dans un navigateur récent : Chrome, Safari, Edge ou Firefox.
2. Au premier lancement, des classes d'exemple sont proposées pour découvrir l'application. On peut les supprimer à tout moment.
3. Créer une classe en choisissant son niveau, puis ajouter les élèves. Le format est « NOM Prénom F » ou « NOM Prénom G », une ligne par élève. On peut coller toute une liste d'un coup.
4. Créer une leçon : choisir le numéro, la date, la durée de l'échauffement et les situations du jour.

Pour l'utiliser sur tablette, on peut héberger le fichier sur GitHub Pages, La Forge ou Firebase Hosting, puis l'ajouter à l'écran d'accueil.

---

## Contenu par niveau

| Situation | 6e · 5e · 4e | 3e |
|---|:---:|:---:|
| Échauffement chronométré | ✓ | ✓ |
| Tests de la leçon 1 (solo, duo, équipe, 7 courses) | | ✓ |
| 4 ou 5 tours (barèmes GNC 1600 m / 2000 m, version 2024) | ✓ | ✓ |
| Fractionné avec contrôle de la ponctualité | ✓ | ✓ |
| 800 m en relais (une équipe de filles, une de garçons, 2 tours) | ✓ | |
| 3000 m collectif en relais | | ✓ |

### Évaluation

| | Échauffement | 4/5 tours | 3000 m | Ponctualité |
|---|---|---|---|---|
| 3e | /6 | /10 | /4 | /2, en bonus |
| 6e · 5e · 4e | /8 | /10 | – | /2 |

---

## Les situations

### Échauffement
- Pendant la course, on touche un élève quand il s'arrête.
- L'élève garde les points correspondant aux minutes courues avant son arrêt.
- Un élève sérieux qui ne s'est arrêté qu'une fois peut récupérer 50 % des points manquants. Par exemple, sur 20 min, un arrêt à 8 min donne 8 points, plus 50 % des 12 points manquants. L'enseignant accorde ou non ce bonus, élève par élève, dans le bilan.
- Ce pourcentage se règle dans **Réglages**.

### 4 ou 5 tours
- Chaque élève court son projet : 4 tours (1600 m) ou 5 tours (2000 m), avec un temps visé. Sous 9' au 1600 m, l'élève passe au 2000 m.
- Le temps visé vient du projet saisi. Sans projet, l'application prend le prochain palier du barème, calculé à partir du meilleur temps de l'élève ou de sa projection.
- À chaque passage, l'application affiche l'écart au temps prévu pour ce tour :

  | Écart | Message |
  |---|---|
  | ± 5 s | Correct |
  | −10 à −5 s | Légère avance |
  | +5 à +10 s | Léger retard |
  | plus de 10 s d'avance | Très en avance |
  | plus de 10 s de retard | Très en retard |

- En 4 tours, la note est bloquée à 13. En 6e, une projection au-delà de 13 est affichée.

### 3000 m collectif (3e)
- Des équipes de 3 à 6 élèves courent en relais, repérées par la couleur du témoin.
- Le témoin part 200 m avant la tablette, puis l'équipe fait 7 passages de 400 m. Le chrono de l'équipe s'arrête au 8e passage.
- Les postes forment des duos. Avec un nombre impair, les trois derniers forment un trio.
- La référence est le record de France de Cassandre Beaugrand, 8'32"86. Les points sur 4 se modifient dans **Réglages** :

  | Temps | Points |
  |---|---|
  | < 8'32 | 4 |
  | 8'32 – 9'10 | 3,5 |
  | 9'10 – 9'50 | 3 |
  | 9'50 – 10'30 | 2,5 |
  | 10'30 – 11'10 | 2 |
  | 11'10 – 11'50 | 1,5 |
  | 11'50 – 12'30 | 1 |
  | 12'30 – 13'10 | 0,5 |
  | au-delà | 0 |

### Fractionné
- On définit des groupes de couleur. Pour chacun : distance, nombre de répétitions, allure (temps ou vitesse) et récupération active ou passive.
- L'enseignant touche l'élève, ou tout le groupe s'il passe ensemble, à chaque passage devant la tablette (tous les 400 m et à la fin).
- L'écran indique l'heure du prochain passage et l'heure de fin prévue pour chaque groupe.
- Ponctualité : à ± 10 s on est à l'heure ; de 10 à 20 s, en avance ou en retard ; au-delà, trop en avance ou très en retard.
- On peut changer un élève de groupe en cours de séance. Le changement prend effet au prochain passage du groupe d'arrivée.

### 800 m (6e à 4e)
- L'application crée automatiquement deux équipes, une de filles et une de garçons.
- Les élèves se répartissent eux-mêmes sur la piste et se relaient sur 2 tours.

---

## Équipes
Dans l'onglet **Équipes**, quatre boutons composent les équipes :
- reprendre celles de la leçon précédente ;
- revenir aux équipes initiales ;
- faire des équipes de même niveau, mélangées à l'intérieur ;
- faire des équipes par niveau, avec des élèves de même niveau ensemble.

On les ajuste ensuite à la main :
- **Déplacer un élève** : appui long sur son prénom, puis glisser vers une autre équipe ou un autre poste.
- **Changer la couleur** : cliquer sur le rond de couleur. Le nom de l'équipe reste modifiable.
- **Équipe vide** : elle disparaît. Le bouton « Créer une équipe vide » permet d'en ajouter une.

## Chronométrage
- Chaque départ se lance depuis l'écran du chrono, qui est déjà affiché avant le départ.
- Un passage touché moins de 30 s après le précédent est ignoré, ce qui évite les doubles touches.
- « Annuler le dernier passage » et « Corriger / arrêt » permettent de rectifier une erreur ou de noter un abandon avec son motif.

## Statistiques et évaluation
- Les graphiques se zooment d'un clic.
- On peut comparer une même activité d'une leçon à l'autre.
- Les classes se comparent sur la vitesse de 80 % des élèves.
- La page d'évaluation donne les notes par élève, avec les colonnes groupées par couleur.

## Impressions
Les impressions sont pensées pour le format A4.

| Document | Format | Contenu |
|---|---|---|
| Fiche enseignant de la leçon | A4 recto-verso | Recto : déroulé, équipes du 3000 m avec schéma de piste et postes, encadrés du fractionné. Verso : tableau des élèves (présence, projet, meilleur temps, temps visé, temps par tour, équipe et poste, groupe de fractionné, notes). |
| Fiches des groupes | Demi-A4 paysage recto-verso (2 par feuille) | Recto : postes du 3000 m avec schéma, puis temps à réaliser à chaque tour du 4/5 tours. Verso : fractionné du groupe (à faire, allure, vitesse, récupération, temps total, heures de passage). |
| Fiches élèves | Demi-A4 paysage | Bilan individuel : courses, échauffements, distance parcourue. |
| Diplôme | A4 paysage | Distance courue, avec une carte d'Île-de-France pour le parcours seul et une carte de France pour la classe, au départ de Villemomble. |
| Fractionné | Fiches de groupe et synthèse | Grille des temps de passage. |

Pour une fiche recto-verso, imprimer en recto-verso, bord long, puis couper la feuille en deux.

> Dans l'aperçu Claude, l'impression et l'export de fichiers sont bloqués par le navigateur. Il faut ouvrir `index.html` directement pour imprimer ou exporter.

---

## Données
- Tout est enregistré dans le navigateur de l'appareil (localStorage). Deux onglets ouverts sur le même appareil restent synchronisés.
- **Réglages → Exporter toutes les données** crée une sauvegarde `.json`. **Importer** la restaure ou la transfère vers un autre appareil.
- La synchronisation en temps réel entre appareils avec Firebase est prévue. Les données sont déjà organisées pour cela : chaque passage est enregistré sous sa propre clé, donc deux appareils qui écrivent en même temps ne s'écrasent pas.

---

## Pour modifier le code

```
app-demi-fond/
├── index.html        ← application complète, prête à héberger
├── build.sh          ← reconstruit index.html à partir de src/
└── src/
    ├── style.css      design (Inter, jaune #D9A400, encre #1A1712, fond #FAF8F2)
    ├── core.js        données, barèmes, calculs (allures, notes, distances)
    ├── ui.js          navigation, classes, élèves, leçons, appel
    ├── teams.js       composition des équipes, glisser-déposer
    ├── races.js       courses : 4/5 tours, 3000 m, 800 m, leçon 1, échauffement
    ├── frac.js        fractionné
    ├── stats.js       statistiques, évaluation, fiches élèves, diplômes, réglages
    └── lessonprint.js fiches de leçon (enseignant et groupes)
```

Après une modification dans `src/`, créer un dossier `dist/` à côté de `build.sh`, puis lancer `bash build.sh`. Il génère `dist/index.html`, qui remplace `index.html`, et `dist/artifact.html`, la version pour l'aperçu Claude. Le code est en JavaScript sans dépendance ni framework.
