# Chrono Demi-fond · Projet Beaugrand

Application web pour mener une séquence de demi-fond en EPS, du 6e au 3e. L'enseignant l'utilise sur le terrain (tablette, téléphone ou ordinateur) pour chronométrer, noter et organiser les groupes. Les élèves s'en servent pour comprendre leur projet de course : allure, temps par tour et ponctualité.

**Version 56 · 17/12/2026.** L'application tient dans un seul fichier, `index.html`. L'accueil est commun aux élèves et aux enseignants : l'**espace élèves** est ouvert à tous, l'**espace enseignant** (les classes) s'ouvre avec le code de synchronisation (voir « Accueil, espace élèves et espace enseignant »). Pour partager les classes entre plusieurs appareils en temps réel, il suffit de saisir le même code de synchronisation sur chacun, sans créer de compte (voir « Synchronisation entre appareils »).

---

## Démarrer

1. Ouvrir `index.html` dans un navigateur récent : Chrome, Safari, Edge ou Firefox.
2. À l'accueil, toucher **Espace enseignant** et saisir le code de synchronisation (une seule fois par appareil). Au premier lancement, des classes d'exemple sont proposées pour découvrir l'application. On peut les supprimer à tout moment.
3. Créer une classe en choisissant son niveau, puis ajouter les élèves. Seuls le **prénom**, l'**initiale du nom** (facultative) et le **sexe** sont enregistrés. Format : « Léa M F » ou « Moussa G », une ligne par élève, et on peut coller toute une liste d'un coup. Si la liste vient de Pronote ou d'un tableur avec les noms complets, seule l'initiale est gardée. Les élèves sont numérotés par ordre alphabétique des prénoms.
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
| Relais en fin de leçon (800 m par défaut, distance et équipes au choix, V38) | ✓ | ✓ |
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
- **État de l'élève et note entre parenthèses** (V25) : dans le bilan, le bouton « État » à côté du nom permet de noter comment se sent un élève qui a fini mais ne va pas bien (malaise, douleur, très essoufflé, nausée, très fatigué, autre) avec une précision libre. Par défaut, sa note est alors **mise entre parenthèses**, par exemple (10,53/20) : elle reste visible mais ne compte ni dans la moyenne de la classe ni dans sa note d'évaluation. On peut aussi noter l'état en gardant la note. L'état apparaît dans la fiche de l'élève et sur sa fiche imprimée.
- **Refaire un échauffement dans la même leçon** (V25) : bouton « Refaire un échauffement » dans le bilan et sur la carte de la leçon, avec la même durée ou une autre. Les échauffements de la leçon sont numérotés (N°1, N°2…), chacun garde son chrono, ses arrêts, ses distances et ses états. Chaque échauffement terminé donne une note ; dans son bilan, on peut choisir « Ne compte pas » pour le garder dans l'historique et les distances sans l'utiliser dans l'évaluation. La durée prévue de la leçon ne change pas.
- **Distance de l'échauffement** : dans le bilan, la colonne « Tours comptés » accepte un nombre décimal (ex. 12,5 ou 12,35), et la colonne « Distance » permet de saisir **directement la distance exacte** en km (ex. 4,85) ou en mètres (ex. 4850), virgule ou point (V25). Les deux colonnes se mettent à jour l'une l'autre. Pour les autres échauffements, la distance est calculée en théorie (vitesse × durée courue), précédée de « ≈ » :
  - si l'élève a déjà des tours comptés sur un ou plusieurs échauffements, on prend **sa vitesse moyenne** sur ces échauffements comptés ;
  - sinon, **7 km/h** par défaut (modifiable dans **Réglages**). Ces distances alimentent le diplôme, les statistiques et la fiche de l'élève.
- Le bilan affiche la **moyenne de la classe** (/20, au centième), la distance totale de la classe et la distance moyenne par élève.

### Double saisie élèves / enseignant (V32, plusieurs observateurs en V33)
Pour confier l'échauffement à un ou plusieurs élèves sur la tablette tout en le saisissant soi-même sur son téléphone.
1. **Sur la tablette** (connectée à internet, espace enseignant ouvert), ouvrir l'échauffement de la leçon et toucher **« Confier cet appareil aux observateurs »**. Sélectionner **un ou plusieurs élèves** (cases à cocher), qui observent ensemble et notent les arrêts sur la même tablette, puis « Confier la tablette ». Les élèves qui ne courent pas ce jour-là (inaptes, dispensés) sont proposés en premier ; un élève présent choisi comme observateur n'est plus compté comme coureur dans la comparaison. On peut rouvrir la sélection pour ajouter ou retirer un observateur sans perdre la saisie.
2. La tablette passe en **mode observateur** : elle n'affiche plus que la saisie de cet échauffement, au nom des observateurs (« Observateurs : Léa M. et Inès D. »). Le reste de l'application est verrouillé, le bouton Retour disparaît. Pour récupérer la tablette, toucher « 🔒 Rendre la tablette » et **saisir le code de synchronisation**.
3. **Sur le téléphone**, ouvrir le même échauffement et le lancer. Le chrono est commun aux deux appareils (même départ). L'élève peut aussi donner le départ depuis la tablette si on le lui demande. Chacun touche les élèves qui s'arrêtent : les deux saisies sont rangées **séparément** dans la base (aucune n'écrase l'autre). Pendant la course, le téléphone indique combien d'arrêts l'élève a notés. À la fin, l'élève peut saisir les tours qu'il a comptés.
4. **Dans le bilan**, la carte « Double saisie : prof et observateurs » nomme d'abord **les observateurs de la situation**, puis le tableau compare chaque coureur : arrêts, 1er arrêt, note /20 et tours, colonnes **« Prof »** et **« Observateurs »**. Les écarts sont surlignés (nombre d'arrêts différent, 1er arrêt à plus de 30 s, note différente, tours à une demi-tour ou plus). Une case « Seulement les écarts » réduit la liste. Pour chaque coureur, on choisit **la saisie qui compte** (« Prof » par défaut, ou « Observateurs »), ou d'un coup pour tous. Les notes et distances du bilan suivent ce choix (mention « 👀 saisie des observateurs »). « Effacer la saisie des observateurs » la supprime.
5. **Fiche de chaque élève observateur** : une carte « 👀 Rôle d'observatrice » (ou d'observateur) donne sa précision pour chaque échauffement observé : pourcentage d'**arrêts bien repérés** (notés à 30 s près), arrêts notés en trop, **écart moyen en tours** et nombre de notes identiques. Ces chiffres sont calculés par rapport à la saisie retenue ; quand ils ont observé à plusieurs, la précision est celle du groupe et la fiche indique « en groupe avec … ». Une ligne résume ce rôle sur la fiche imprimée (demi-page).
- Les deux appareils doivent être synchronisés (même code). Sans internet sur la tablette, le départ donné sur le téléphone n'arrive pas : l'élève touche alors « Départ » au signal.
- « Recommencer l'échauffement » efface aussi la saisie de l'élève.
- Données : `warmObs/<échauffement>` = { who (élèves observateurs, V33), by (1er observateur), stops (arrêts de l'élève), laps (tours de l'élève), pick (coureurs pour qui la saisie de l'élève compte) }.

### Observateurs pour toutes les situations (V42)
Le même mode observateurs existe maintenant pour **le 4/5 tours, le 3000 m collectif, le relais, les courses de la leçon 1 et le fractionné**. Le bouton « 📱 Confier cet appareil aux observateurs » apparaît sur l'écran du chrono (course prête ou en cours, fractionné prêt ou en cours). Sur téléphone, il n'y a plus de texte à côté du bouton : l'explication est dans la fenêtre qui s'ouvre.
- **Choix des observateurs** : les élèves qui ne courent pas dans cette situation (absents, inaptes, élèves de l'autre demi-groupe) sont proposés en premier. Le prof garde la situation ouverte sur son téléphone ; le chrono est commun.
- **Ce que notent les observateurs** : 4/5 tours et leçon 1 : ils touchent le coureur à chaque passage sur la ligne (même règle que le prof : passage ignoré à moins de 30 s du précédent). 3000 m et relais : ils touchent la couleur de l'équipe à chaque passage du témoin devant la tablette. Fractionné : ils pointent chaque élève qui passe (ou « Tout le groupe passe ensemble ») et voient le jugement (à l'heure, en avance…). Bouton « Corriger » pour retirer le dernier passage ou pointage. À la fin, la tablette affiche leur bilan, puis « Rendre la tablette » (code de synchronisation).
- **Comparaison** (bilan de la course ou récapitulatif du fractionné), carte « Double saisie : prof et observateurs » : courses : passages et temps (prof / observateurs) et plus grand écart sur un passage, surligné au-delà de 2 s ; fractionné : pointages, ponctualité et jugements identiques. Pour chaque coureur, équipe ou élève, **la saisie qui compte** est celle du prof par défaut ; choisir « Observateurs » fait compter la leur pour le temps, la note, les records ou la ponctualité. « Modifier les temps » corrige la saisie retenue.
- **Fiche de l'élève** : la carte « 👀 Rôle d'observateur » regroupe toutes les situations observées avec le pourcentage de saisies justes (échauffement : arrêt à 30 s près ; course : passage à 2 s près ; fractionné : même jugement).
- Données : `raceObs/<course>` = { who, by, at, pass (passages par équipe ou coureur), pick } ; `fracObs/<séance>` = { who, by, at, checks (pointages par groupe), pick (élèves) }.

### Observateurs : présents seulement, retirés de la situation (V47)
- **Un élève absent ne peut pas être observateur** : il n'apparaît plus dans la fenêtre « Confier cet appareil aux observateurs ». Les inaptes restent proposés (ils sont présents).
- **Un élève présent et apte choisi comme observateur ne compte pas dans la situation** : il est retiré automatiquement, avec le même mécanisme que « ➖ Retirer un élève » (V44) : pas de note, de temps ni de distance pour cette situation ; au relais pas encore parti, les équipes sont refaites sans lui. Dans l'encadré « Un élève n'a pas fait la situation ? », il apparaît avec la mention « 👀 observateur / observatrice » et « ↩ Remettre ».
- Si on l'enlève des observateurs (en rouvrant la fenêtre), il est remis dans la situation. Un élève retiré à la main (V44) n'est pas remis.
- Données : `warmOut/<clé>/<élève>` = `'obs'`, `frac/<séance>/out/<élève>` = `'obs'`, `races/<course>/out/<élève>` = { …, obs: true }, `races/<course>/pre/<élève>` = `'obs'` (relais pas encore parti). La reconstruction des équipes ou des coureurs (appel modifié) ne remet pas un élève retiré.

### 4 ou 5 tours
- Chaque élève court son projet : 4 tours (1600 m) ou 5 tours (2000 m), avec un temps visé. **Dès 12/20 au 4 tours, l'élève passe au 5 tours** (V26, même règle pour tous les niveaux et les deux sexes). Le temps correspondant vient du barème du niveau et du sexe : 1600 m en 11'00 (filles) / 10'00 (garçons) en 6e, 10'00 / 9'20 en 5e, 10'00 / 9'00 en 4e, 10'00 / 8'40 en 3e. La distance proposée par défaut, les conseils de la fiche élève, de l'espace élèves et les modalités suivent cette règle (réglée dans `src/core.js`, `SWITCH5_NOTE`).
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
- **Fin de la situation avant l'arrivée de tous** : le bilan liste les élèves non arrivés et demande la raison :

  | Raison | Effet sur la note |
  |---|---|
  | Blessé | non noté (la course ne compte pas) |
  | S'est arrêté | **0/20**, compte dans la moyenne |
  | Autre | non noté |
  | Temps insuffisant dans la leçon | non noté |

- Le bilan affiche la **moyenne de la classe** en note /20 (au centième), calculée sur les élèves notés.
- **Trier les résultats (V53)** : au-dessus du tableau des résultats, « Trier par » propose cinq classements. Le choix est gardé sur l'appareil.

  | Tri | Ordre | Colonne ajoutée |
  |---|---|---|
  | Ordre d'arrivée (V55) | dans l'ordre où ils ont franchi la ligne (départ commun : les 4 tours arrivent avant) | temps d'arrivée et nombre de tours |
  | Vitesse (par défaut) | vitesse moyenne en km/h, du plus rapide au plus lent ; les 4 tours et les 5 tours se comparent | vitesse en km/h, temps moyen au tour et 4T / 5T (V55) |
  | Alphabétique | par prénom ; le rang reste celui de la vitesse | – |
  | Régularité | écart moyen (en s) entre chaque tour et le temps moyen au tour, du plus petit au plus grand | ± écart, étiquette (≤ 2 s très régulier, ≤ 5 s régulier, ≤ 10 s irrégulier, au-delà très irrégulier) et tour le plus rapide / le plus lent |
  | Progression | gain sur son meilleur temps des courses précédentes au même nombre de tours, en % de vitesse ; à la première course sur ce nombre de tours (passage au 5 tours), comparaison avec sa meilleure vitesse sur l'autre distance | % de progression, « record battu de… » ou « à … du record », record d'avant |

  Le rang affiché suit le tri choisi (sauf en alphabétique). Les élèves sans valeur (moins de 2 tours, première course, non arrivé) sont en bas de la liste.
  Captures : `apercus/tri-4-5-tours-v53/` (tablette et téléphone, classe d'exemple 5e C).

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
- **Représentativité groupe par groupe (V46)** : dans le récapitulatif, chaque groupe a « Ce groupe compte-t-il ? » (Oui / Non) et, s'il ne compte pas, une case pour la raison (ex. chrono arrêté). Le groupe reste affiché, hachuré, avec « Ne compte pas », mais ses passages sortent de la ponctualité (note de fractionné). Réversible. Le réglage « Cette séance est-elle représentative ? » s'applique toujours à toute la séance.
- **Résumé du groupe (V46)** : sous les réglages, la note 4 tours et 5 tours obtenue si l'on tenait la vitesse cible du groupe (filles et/ou garçons selon les élèves du groupe, barème du niveau de la classe), avec les temps correspondants. Même résumé dans l'éditeur d'un programme de la banque quand un niveau est choisi.
- L'enseignant touche l'élève, ou tout le groupe s'il passe ensemble, à chaque passage devant la tablette (tous les 400 m et à la fin).
- L'écran indique l'heure du prochain passage et l'heure de fin prévue pour chaque groupe.
- Ponctualité : à ± 10 s on est à l'heure ; de 10 à 20 s, en avance ou en retard ; au-delà, trop en avance ou très en retard.
- On peut changer un élève de groupe en cours de séance. Le changement prend effet au prochain passage du groupe d'arrivée.
- **Récupération active** (V34) : avant, le type de récup ne changeait rien au calcul, l'appli supposait toujours que le groupe repartait de l'endroit où il s'était arrêté, et un groupe en récup active pouvait être jugé en avance ou en retard alors qu'il respectait son travail. Désormais, en récup active, on indique la **distance de la récup active** (m) : les élèves la parcourent pendant le temps de récupération en trottinant, puis **en marchant si besoin** pour rejoindre la ligne avant la fin de la récup (ex. 200 m de course + 200 m de récup active : il reste 40 m, on les fait en marchant tant qu'on est dans le temps de récup). Valeur proposée : de quoi finir le tour (200 m pour des 200 m, 100 m pour des 300 m). Les passages devant la tablette suivent la distance réelle (course + récup) ; un passage pendant la récup ou sur la ligne en fin de récup est **à l'heure s'il a lieu dans le temps de récupération** (la grille affiche « entre … et … ») ; arrivé en retard sur la ligne, le groupe repart plus tard et la suite est comptée depuis ce moment. 0 m = comme une récup passive. Un passage à moins de 100 m de l'arrivée se confond avec elle.
- **Saisie de la récupération** (V34) : un nombre seul est lu en secondes (« 30 » = 30 s, « 45 » = 45 s), sauf en dessous de 10 où il est lu en minutes (« 2 » = 2'00). Avant, « 20 » ou « 30 » pouvaient être lus comme 20 ou 30 minutes.
- **Rectifier une séance a posteriori** (V34) : les heures de passage touchées sont gardées telles quelles, donc tout peut être recalculé.
  - **Modifier le travail du groupe** (bouton dans le récapitulatif, et « Modifier » dans l'en-tête du groupe pendant la séance) : distance, répétitions, temps ou vitesse, récupération, type de récup et distance trottinée. Les jugements sont recalculés aussitôt.
  - **Rectifier les jugements** (récapitulatif) : un tableau passage par passage montre, pour chaque élève, l'écart au temps prévu et le jugement. On peut choisir un autre jugement ou « Ne compte pas » (le passage sort du calcul de la ponctualité), élève par élève ou pour tout le passage d'un coup. Les jugements rectifiés sont marqués ✎ avec le jugement automatique entre parenthèses ; « Tout remettre en automatique » annule les rectifications du groupe.
  - Le récapitulatif signale un groupe en récup active sans distance trottinée.
- **Graphique vitesses et ponctualité** (V45) : pendant la séance, sous chaque groupe parti, et dans le récapitulatif. **V46 : il s'ouvre en touchant le bouton « 📈 Vitesses, ponctualité et notes »** du groupe (fermé par défaut).
  - **Notes 4 / 5 tours (V46)** : en haut à droite, la note que les filles et les garçons du groupe auraient au 4 tours (1600 m) et au 5 tours (2000 m) s'ils tenaient leur vitesse moyenne ; sur la ligne de chaque élève, la même chose avec sa propre vitesse moyenne. Barème du niveau de la classe et du sexe de l'élève ; au 4 tours la note officielle s'arrête à 13 (projection entre parenthèses en 6e) ; dès 12/20 au 4 tours, on passe au 5 tours.
  - En haut : un point par élève et par passage, à la **vitesse estimée** sur la portion courue depuis le passage précédent du groupe (distance ÷ (temps de course prévu + écart au temps prévu) ; la récupération ne compte pas). Ligne pointillée = vitesse cible. Les bandes de couleur traduisent la tolérance en vitesse : vert = à l'heure (± 10 s), bleu = en avance, orange = en retard. La couleur du point = le jugement retenu (rectifications comprises).
  - Les passages pendant une récup active (ou sur la ligne en fin de récup active) n'ont pas de vitesse : la colonne est marquée « récup ». Un pointage qui donnerait plus de 1,6 × la vitesse cible est considéré comme douteux et n'est pas placé.
  - En dessous : une ligne par élève, une case par passage (H à l'heure, A / R en avance / en retard, A+ / R+ au-delà de 20 s, case hachurée = pas encore passé), sa vitesse moyenne et sa ponctualité (1 point à l'heure, ½ entre 10 et 20 s : même calcul que le tableau du récapitulatif). Toucher un élève met sa ligne en évidence sur le graphique.
  - En tête : % de passages à l'heure du groupe et vitesse moyenne.

### Programmes de fractionné (banque)
- **V45 : chaque programme s'enregistre séparément.** Un programme = le travail d'un groupe (distance, répétitions, temps ou vitesse, récupération, niveau facultatif), sans les élèves. Il n'est plus nécessaire d'enregistrer les trois groupes d'une séance.
  - Accueil → **Programmes de fractionné** → **➕ Créer un programme** : un programme seul, directement dans la banque. Chaque programme peut être **modifié**, dupliqué, renommé ou supprimé.
  - Dans une séance (réglage, chrono ou récapitulatif), **💾 Enregistrer des programmes** : on coche un seul groupe, plusieurs ou tous, avec un nom pour chacun (l'appli signale un programme déjà présent dans la banque). Le bouton **💾 Enregistrer ce programme** d'un groupe enregistre ce groupe seul. Dans l'éditeur d'une séance complète, **💾 Programme** fait de même pour un groupe.
  - **Nouvelle séance** : on coche un ou plusieurs programmes de la banque, chacun devient un groupe (les programmes du niveau de la classe sont en tête). On peut aussi partir d'une séance complète enregistrée ou d'une séance vierge de 1 à 5 groupes. Dans une séance, chaque groupe peut aussi **reprendre un programme de la banque**.
  - Les programmes sont les anciens « modèles de groupe » (V38) : ceux déjà enregistrés apparaissent dans la banque. Ils sont synchronisés comme le reste (même code de synchronisation).
- **Séances complètes** : dans **Programmes de fractionné**, **Créer une séance complète** ouvre l'éditeur (tous les groupes ensemble).
- On y règle le nom du modèle, le niveau (ou tous niveaux), puis chaque groupe : couleur, nom, distance, répétitions, temps ou vitesse cible, récupération active ou passive. La durée totale et les heures de passage s'affichent au fur et à mesure.
- L'enregistrement est automatique. Un modèle peut être modifié, dupliqué ou supprimé.
- **Modèles de groupe (V38)** : dans une séance, le bouton **💾 Modèle** d'un groupe enregistre seulement le travail de ce groupe (distance, répétitions, temps ou vitesse, récupération), sans les élèves. Chaque groupe d'une séance peut ensuite **appliquer un modèle de groupe** (liste en haut du groupe). Le bouton « Enregistrer un groupe comme modèle » (bas de l'écran et bilan) demande quel groupe enregistrer. Les modèles de groupe se renomment et se suppriment dans **Modèles de fractionné** ; les anciens modèles de séance complète sont gardés et toujours proposés à la création d'une séance.
- **Saisie de la récupération (V38)** : « 30 », « 30 s », « 30 sec », 30" (même avec les guillemets du clavier iPad) = secondes ; « 1'30 », « 1:30 », « 1,30 », « 1 min 30 » = 1 min 30 ; « 2 min » ou « 2' » = 2 minutes ; un nombre seul de 1 à 5 = minutes. Un message confirme la durée comprise (ex. « Récupération : 45 secondes ») et le champ se sélectionne entièrement quand on le touche. Avant, « 30 s » était lu comme 30 minutes.
- À chaque nouvelle séance de fractionné, les modèles sont proposés ; les élèves sont placés dans les groupes au moment de la séance.

### Relais (tous niveaux, V38 ; remplace le 800 m)
- Situation **Relais** placée **en fin de leçon**, pour tous les niveaux (ajoutée en 3e).
- **Distance au choix**, 800 m par défaut (liste de 400 à 3000 m, ou autre distance). Si elle n'est pas un multiple de 400 m, le départ est donné avant la tablette (ex. 1000 m : départ 200 m avant la tablette, puis 2 passages de 400 m).
- **Équipes** : non mixtes par défaut (filles / garçons, 1 à 4 équipes par sexe), mixtes (2 à 6 équipes), ou équipes de la classe. Les équipes sont de niveau proche (répartition en serpentin d'après la meilleure course de chacun). Toucher un prénom le fait passer dans l'équipe suivante.
- **Statistiques** : section « Relais » dans les statistiques de la classe (équipes arrivées, temps, km/h) ; dans **Comparer les classes**, indicateur « Relais km/h » par leçon et tableau « Relais entre classes » (meilleur temps filles, garçons, mixte par distance).
- Les anciens 800 m restent lus comme des relais de 800 m filles / garçons.
- **Retirer un élève avant le départ (V44)** : sous les équipes, « ➖ Retirer un élève » : l'élève présent qui ne court pas est sorti du relais et les équipes sont refaites sans lui (aussi depuis l'écran du chrono tant que le départ n'est pas donné). « ↩ Remettre » le replace.

### Retirer un élève qui n'a pas fait la situation (V44)
- À la fin de chaque situation (**échauffement, 4/5 tours, 3000 m, relais, tests de la leçon 1, fractionné**), un encadré « Un élève n'a pas fait la situation ? » propose **➖ Retirer un élève**. On touche un ou plusieurs élèves, puis « Retirer ».
- L'élève retiré **ne compte plus du tout** pour cette situation : pas de note, pas de temps, pas de distance, pas dans la moyenne de la classe ni dans les records. Il reste marqué présent à la leçon.
- Échauffement : sa note et sa distance du jour disparaissent (fiche élève : « retiré »). 4/5 tours : sa ligne disparaît des résultats. 3000 m et relais : il ne reçoit pas le temps ni les points de son équipe, le temps de l'équipe ne change pas. Fractionné : ses pointages ne comptent pas dans la ponctualité.
- Rien n'est effacé : le nom apparaît dans l'encadré avec **↩ Remettre**, qui rend l'élève et ses données (passages, arrêts, pointages).

---

## Classes
- Le bouton **Supprimer la classe**, en bas de l'onglet Leçons, efface la classe, ses élèves, leçons, courses et notes, sur tous les appareils synchronisés. Une confirmation est demandée, puis le bouton **Annuler** du message permet de la restaurer pendant quelques secondes. Pour garder une trace, exporter d'abord les données dans Réglages.

## Leçons (V31 : renommer)
- **Ordre des situations** (V35) : quel que soit l'ordre d'ajout, la leçon affiche toujours l'échauffement, (les tests de la leçon 1 en 3e), le 4/5 tours, le 3000 m (3e seulement), le fractionné, puis le 800 m (6e à 4e seulement). Même ordre sur la fiche imprimée.
- **Absents et inaptes** (V35) : l'appel compte partout. Échauffement : seuls les présents sont notés. 4/5 tours : tant que la course n'est pas partie, un élève marqué absent ou inapte est retiré de la liste, et un élève repassé présent y est ajouté. 800 m et 3000 m : les équipes sont refaites avec les présents au moment d'« Aller au chrono », et un relayeur marqué absent ensuite est retiré au départ. Fractionné : un élève absent ou inapte n'apparaît plus dans son groupe ni dans le chrono.
- **Distance de chacun au 800 m** : distance de l'équipe ÷ nombre de relayeurs, soit 400 m ÷ nombre d'élèves × 2 tours. Même calcul pour le temps.
- Bouton **✏️ Renommer la leçon**, en bas de la page de la leçon (à côté de « Supprimer la leçon ») : on lui donne un nom (ex. « Test VMA »), jusqu'à 60 caractères. Le nom remplace « Leçon N » dans la liste des leçons, l'en-tête de la leçon, l'échauffement, les courses, le fractionné et les fiches imprimées ; le numéro reste affiché à côté et ne change pas (ordre, statistiques, « L3 » des tableaux). Laisser vide pour revenir à « Leçon N ». Donnée : `classes/<id>/lessons/<leçon>/name`.

## Équipes
Dans l'onglet **Équipes**, quatre boutons composent les équipes :
- reprendre celles de la leçon précédente ;
- revenir aux équipes initiales ;
- faire des équipes de même niveau, mélangées à l'intérieur ;
- faire des équipes par niveau, avec des élèves de même niveau ensemble.

On les ajuste ensuite à la main :
- **Déplacer un élève** : appui long sur son prénom, puis glisser vers une autre équipe ou un autre poste.
- **V51 : la page défile pendant le glisser.** En gardant le doigt (ou la souris) près du haut ou du bas de l'écran, la page défile, d'autant plus vite qu'on est près du bord, jusqu'à faire apparaître le groupe ou l'équipe voulu ; il suffit de s'éloigner du bord pour arrêter. Valable pour tous les glisser-déposer de l'application : équipes (onglet Équipes, 3000 m, leçon 1) et groupes de fractionné.
- **Changer la couleur** : cliquer sur le rond de couleur. Le nom de l'équipe reste modifiable.
- **Équipe vide** : elle disparaît. Le bouton « Créer une équipe vide » permet d'en ajouter une.

## Chronométrage
- Chaque départ se lance depuis l'écran du chrono, qui est déjà affiché avant le départ.
- Un passage touché moins de 30 s après le précédent est ignoré, ce qui évite les doubles touches.
- « Annuler le dernier passage » et « Corriger / arrêt » permettent de rectifier une erreur ou de noter un abandon avec son motif. Chaque passage au 4/5 tours affiche aussi un bouton « Annuler » pendant quelques secondes.
- **Rectifications** (bouton « Corriger / arrêt », puis toucher l'élève ; ou bouton « Corriger » sur la ligne de l'élève dans le bilan) :
  - *Élève oublié à un tour* : choisir le tour oublié ; le passage manquant est placé au milieu des deux passages voisins, et la tuile, le compteur de tours et l'écart au temps prévu se recalent aussitôt.
  - *Mauvais élève touché* : « Passage touché par erreur : le donner à… » déplace le dernier passage vers le bon élève, avec son heure exacte.
  - *Arrivée manquée* : saisir le temps lu sur la montre ; s'il manque plusieurs passages, ils sont répartis régulièrement. Si l'élève est déjà arrivé, ce champ corrige son temps final.
- **Modifier les temps (bilan d'une course)** : le bouton « ✏️ Modifier les temps », au-dessus du tableau des résultats, transforme la colonne Temps en cases modifiables pour toute la classe. On tape le bon temps (ex. 1'11"4, 8'45 ou 8:45) puis on passe à la ligne suivante : c'est enregistré aussitôt, le classement, la vitesse, la médaille et la note se recalculent. Les temps de passage intermédiaires sont gardés. Un élève non arrivé à qui on donne un temps est compté arrivé (son motif d'arrêt est retiré). « ✓ Terminer » referme le mode.
- **« Attendu dans… / attendu depuis… » (V52)** : sur chaque tuile du 4/5 tours, du 3000 m, du relais et de la leçon 1, une ligne annonce le prochain passage (« Passage 3/4 attendu dans 01:12 »), calculé à la vitesse du dernier tour ; elle passe en rouge (« attendu depuis… ») quand le coureur est en retard sur ce calcul. Le fractionné l'avait déjà ; l'élève observateur le voit aussi, dans toutes les situations.
- **Alerte « ⚠ Tour oublié ? »** : au 4/5 tours, un tour au moins 1,7 fois plus long que le tour prévu (ou que son tour le plus rapide) est signalé sur la tuile et par un message, pour corriger tout de suite.

## Statistiques et évaluation
- **Échauffements dans la note** (onglet Évaluation) : « Tous », « Tous sauf le moins bon » ou « Tous sauf les 2 moins bons » (V36), pour ne pas pénaliser un élève qui passe à côté d'une ou deux leçons. Au moins une note est toujours gardée (avec 2 échauffements, seul le moins bon est retiré).
- **Fractionné dans la note** (onglet Évaluation, V36) : « Toutes les séances », « Sans la moins bonne » ou « Sans les 2 moins bonnes ». Les séances sont classées élève par élève selon sa ponctualité dans chaque séance ; les moins bonnes sont retirées (au moins une gardée), puis le calcul habituel s'applique aux passages restants, marge d'adaptation comprise. Par défaut : toutes les séances.
- Les graphiques se zooment d'un clic.
- On peut comparer une même activité d'une leçon à l'autre.
- Les classes se comparent sur la vitesse de 80 % des élèves.
- **Onglet Diplômes (V56)** : dans Statistiques de la classe, un bouton « 📊 Statistiques / 🎓 Diplômes ». Côté Diplômes : chiffres de la classe (distance, ville atteinte, marathons, moyenne par élève) ; **« Télécharger les N diplômes (PDF) »** ouvre tous les diplômes d'un coup (un par page A4 paysage, même échelle de carte) : choisir « Enregistrer au format PDF » pour un seul fichier ; **« Données des diplômes (tableur CSV) »** ; tableau des données de chaque diplôme (distance, temps de course, ville atteinte, prochaine ville, marathon, distance cumulée à la fin de chaque leçon, meilleur 3000 m et record battu ou tenté en 3e), trié par N°, prénom ou distance, avec un bouton Diplôme par élève et une ligne Classe.
- La page d'évaluation donne les notes par élève, avec les colonnes groupées par couleur. Les notes sont **exactes, au centième** (ex. 14,69), sans arrondi au quart de point.

## Aménagements pour raison(s) médicale(s) (V27, règles revues en V29 et V30)
Pour un élève asthmatique à l'effort, en reprise après une blessure ou suivi médicalement. Pas de rôle méthodologique ou social particulier : l'élève court avec sa classe et son équipe.
- **Côté enseignant** : onglet **Aménagements** de la classe (à côté d'« Évaluation »), ou depuis la fiche de l'élève. Deux croix, réglées séparément dans la fenêtre de l'élève : la **croix verte** pour un élève qui bénéficie d'un aménagement, la **croix rouge** pour un élève **asthmatique** (V30). Elles suivent son prénom partout (appel, chronos, équipes, fractionné, listes, évaluation) ; un élève peut avoir les deux.
  - **Échauffement** : même durée que la classe, avec une **zone de marche autorisée**. Quand il marche dans la zone, on ne le touche pas ; hors zone, un arrêt compte comme pour les autres. Sa tuile rappelle « 🚶 zone de marche ».
  - **Asthme (croix rouge), échauffement** : à chaque échauffement, dans le bilan, l'enseignant choisit pour l'élève **Normal**, **Arrêts autorisés** (ses arrêts ne sont pas comptés) ou **Effort réduit** (la note est calculée sur la distance courue en un nombre de minutes choisi, la moitié de la durée par défaut). C'est à son appréciation, échauffement par échauffement.
  - **4 ou 5 tours** (aménagement et/ou asthme) : note = **moitié performance** (note du barème ÷ 2, sur 10) + **moitié projet** (sur 10 : 10 points, moins ½ point toutes les 8 s d'écart entre son temps et son temps prévu, en avance ou en retard). Le temps prévu est celui de la course, sinon son estimation, sinon son projet. Sans temps prévu, seule la note du barème compte. Le détail apparaît dans le bilan de la course.
  - **3000 m (3e)** : chaque relais est **réduit de 20 %** en course, et les 20 % restants sont faits **en marchant** jusqu'au poste (ex. relais de 100 m : 80 m en courant + 20 m en marchant). C'est indiqué sous le positionnement des équipes, sur les fiches imprimées des équipes et des groupes, et sur les fiches. L'animation « Préparer mon 3000 m » de l'espace élèves ne montre plus de coureur aménagé (retiré en V30).
  - **Jour de crise** : à l'échauffement, « État » puis note entre parenthèses ; au 4/5 tours, raison d'arrêt « 🩺 Raison médicale » (non noté, pas 0).
- **Côté élève** : depuis la V40, l'espace élèves n'affiche plus de bloc aménagement (l'estimation suit le barème normal) ; l'élève aménagé voit sa note avec l'enseignant. Les modalités d'évaluation (et les PDF) expliquent les règles.
- Données : `classes/<id>/amenag/<élève>` = { on, asthma, why, walkZone, toursAm, collRed, note } ; choix d'échauffement des asthmatiques : `classes/<id>/warmAsth/<échauffement>/<élève>` = { m: 'stops' | 'min', min }. Aperçus : `apercus/amenagements-v29/` et `apercus/asthme-projet-v30/`.

## Note de projet pour tous au 4/5 tours (V30)
Option de l'onglet **Évaluation** de la classe : « Note de projet » Non (par défaut) ou **Oui : 2 pts sur 10**. Si l'enseignant l'active, la note de 4/5 tours des élèves sans aménagement devient : note du barème × 0,8 + **projet sur 4** (4 points, moins ½ point toutes les 8 s d'écart entre le temps couru et le temps prévu, en avance ou en retard). Les 2 points sur 10 de la note de 4/5 tours correspondent donc à 4 points sur la note /20. Sans temps prévu, seule la note du barème compte. Si l'option n'est pas activée, rien ne change. Dans l'espace élèves, la case « Mon professeur compte la note de projet » (cochée d'office si l'option est active pour le niveau) ajoute le champ « Temps prévu » et le détail du calcul. Les élèves aménagés ou asthmatiques gardent leur calcul moitié performance, moitié projet. Données : `classes/<id>/evalCfg/projet`.

## Accueil, espace élèves et espace enseignant (V22)
- **Accueil commun** : deux cartes, *Espace élèves* et *Espace enseignant*. On peut donc donner la même adresse aux élèves et aux enseignants.
- **Espace enseignant verrouillé** : sans code de synchronisation mémorisé sur l'appareil, aucun écran de classe n'est accessible (accueil des classes, leçons, chronos, notes, réglages). Le code est **vérifié dans la base** : il doit déjà contenir des données, sinon il est refusé. Une fois accepté, il est mémorisé : sur cet appareil, l'enseignant arrive ensuite directement sur ses classes. La première ouverture demande une connexion internet.
- Le bouton « 🔒 Enseignant » en haut à droite et les 5 touches sur le titre ouvrent aussi la saisie du code.
- **Repasser dans l'espace élèves** (V23) : dans l'espace enseignant, toucher le bouton de synchronisation en haut à droite. Trois choix : *Verrouiller et passer à l'espace élèves* (appareil prêté aux élèves : il faudra ressaisir le code pour revenir), *Voir l'espace élèves sans verrouiller* (pour le montrer en classe, Retour ramène aux classes), ou *Réglages de la synchronisation*.
- **Reverrouiller un appareil** : aussi possible dans Réglages › *Arrêter la synchro et verrouiller cet appareil*.
- Un nouveau code se crée seulement depuis les Réglages d'un appareil déjà ouvert. Pour un collègue, lui donner le code existant.
- **Espace élèves**, sans code : l'élève choisit son niveau (6e, 5e, 4e, 3e) et fille ou garçon, puis :
  - lit ses **modalités d'évaluation** et les barèmes, et les **télécharge en PDF** ;
  - **prépare son 4 ou 5 tours** : il choisit une note visée et obtient le temps à faire, le temps au tour et aux 200 m, la vitesse ;
  - **estime sa note** en saisissant ses performances : échauffements (durée, minute du premier arrêt, coup de pouce), temps de l'équipe au 3000 m (3e), temps au 4 ou 5 tours (avec le palier suivant à viser), passages au fractionné. Le calcul suit les mêmes règles que le tableau de l'enseignant (moins bon échauffement retiré, moyenne des 2 meilleures courses, etc.). En 3e, la note est donnée sans et avec le bonus de ponctualité.
  - **Calcul du 4 ou 5 tours au choix** (V24) : moyenne de toutes les courses, des 2 meilleures, ou la meilleure (par défaut, le calcul choisi par l'enseignant). Les 4 tours et 5 tours comptent ensemble : une note de 4 tours meilleure qu'une note de 5 tours est retenue.
  - **Préparer mon 3000 m en équipe** (3e, V24) : nombre d'élèves (3 à 6) et objectif (palier du barème, record de France, ou temps libre) → temps de l'équipe, temps à tenir sur 100 m, 200 m et par tour, relais et distance de chaque coureur, temps de course et repos. À droite, un schéma de la piste (tablette, départ, postes) **animable** (lecture, pause, vitesse) : on voit le témoin passer de poste en poste et chaque coureur rester au poste où il arrive. Stratégie : N coureurs pour N−1 postes, le coureur 1 part avec le témoin 200 m avant la tablette (3 élèves : relais de 200 m ; 4 : 200/100/100 m ; 5 : 100 m ; 6 : 80 m).
  - **Refonte V38 (simplifier la compréhension)** : après le niveau, fille/garçon et les modalités, l'élève ouvre **« Le barème pour estimer ma note »** (règle de l'échauffement, extrait du barème 4/5 tours de son sexe, ponctualité, barème du 3000 m en 3e), puis **une grande case-bouton par partie, une par ligne**, aux couleurs de la note estimée : Échauffement (jaune), 4 ou 5 tours (vert), Fractionné (rose), Projet Beaugrand 3000 m collectif (bleu, 3e). Chaque case affiche son résumé et ses points ; la toucher ouvre la saisie.
    - **Échauffement** : nombre de leçons effectuées et nombre d'arrêts au total. Des cases par leçon apparaissent pour préciser les arrêts de chaque leçon (facultatif). L'arrêt est compté à la moitié du temps : 0 arrêt = 20/20, 1 arrêt = 15/20 (moitié + coup de pouce), 2 = 10/20, puis divisé par 2 à chaque arrêt de plus dans la même leçon (5 ; 2,5…). Sans détail : un seul arrêt par leçon, avec le coup de pouce. Plus d'arrêts que de leçons sans détail : arrêts répartis entre les leçons, sans coup de pouce (1 arrêt = 10/20) — choix de Louis du 08/12. Puis le calcul de la classe (sans le moins bon, etc.).
    - **4 ou 5 tours** : nombre de tours et temps de chaque course, avec le projet de la prochaine course (note visée → temps, temps au tour).
    - **Fractionné** : l'élève choisit le profil qui lui ressemble (toujours à l'heure ; à l'heure, quelques fois en retard/avance ; irrégulièrement à l'heure ; quelques fois très en retard/avance ; souvent très en retard/avance), calculé sur 10 passages avec la règle et la marge de l'enseignant (2 ; 2 ; 1,5 ; 1,2 ; 0,6 sur 2). Il peut aussi compter ses passages. **Animation « C'est quoi, un fractionné ? »** : répétitions, distance, temps ou vitesse, récupération (de base 8 × 200 m en 1 min, 30 s de récup) ; le temps défile en accéléré (×15, réglable ×5 à ×60).
    - **3000 m collectif (3e)** : temps réalisé par l'équipe (points /4), nombre d'élèves du groupe (anime le schéma des relais), objectif.
  - **📝 Ma fiche de suivi (PDF)** (V40) : demi-feuille A4 paysage, recto-verso. Recto : échauffement (minutes à courir / nombre de fois où j'ai marché, 10 leçons), 4 ou 5 tours (j'entoure 4 ou 5, mon temps, et **mon projet pour la prochaine course** : note visée, temps à faire, temps au tour), 3000 m en 3e (un prénom par colonne + temps), fractionné (répétitions, distance, temps d'exercice, récup, % de réussite donné par le professeur ou j'entoure très en avance… très en retard). Verso : barèmes 4 et 5 tours du niveau (et 3000 m en 3e), règles en bref, note estimée. Rien sur l'aménagement médical. Impression : 2 demi-fiches par feuille A4 portrait, trait de coupe au milieu ; recto-verso **bord long**, chaque verso tombe derrière son recto. Côté enseignant : fiche d'un élève ou de toute la classe **préremplie** avec ce que l'application connaît (boutons « 📝 Fiche(s) de suivi préremplie(s) »). Sous la note estimée (verso), un **QR code** ouvre le site directement sur l'espace élèves pour y entrer ses résultats (V41). L'adresse se règle dans Réglages › « Adresse du site pour les élèves » (par défaut https://louisodilonschneider-web.github.io/Projet-Beaugrand/ ; l'adresse terminée par `#eleves` ouvre l'espace élèves). Fichiers vierges dans `fiches/`.
  - **🖨 Imprimer ma page** : une fiche A4 d'auto-évaluation (performances, note estimée, objectifs, lignes pour écrire son prochain objectif).
  - Ces saisies restent sur l'appareil de l'élève : rien n'est envoyé dans la base.
- **Marge d'adaptation de la ponctualité** (V24, élèves et enseignant) : si l'élève n'a aucun passage à plus de 20 s et au plus 20 % de passages entre 10 et 20 s (ex. 8 à l'heure et 2 entre 10 et 20 s sur 10), il a tous les points de ponctualité ; sinon, calcul de base. Pourcentage réglable dans Réglages › « Fractionné : ponctualité ». Dans le tableau des notes, « ✓ marge » signale les élèves concernés ; le document des modalités l'explique.
- Remarque : les données déjà enregistrées sur un appareil verrouillé restent dans sa mémoire locale, mais l'application ne les affiche plus.

## Modalités d'évaluation pour les élèves (V21)
- Depuis l'accueil, carte **« Modalités d'évaluation et barèmes »** : un bouton par niveau (6e, 5e, 4e, 3e).
- Le document, écrit pour les élèves, explique le calcul de la note (parties et points), l'échauffement (formule, coup de pouce, exemple), le 4/5 tours, la ponctualité au fractionné, et donne les **barèmes 1600 m et 2000 m filles / garçons** avec le temps au tour. En 3e : barème du 3000 m collectif, médailles de la leçon 1 et records de la promo (3 pages ; 2 pages en 6e-4e).
- Il suit les réglages de l'application (barème du 3000 m, % du coup de pouce, médailles) et le mode de calcul choisi dans l'onglet Évaluation, si toutes les classes du niveau ont le même.
- **« ⬇ Télécharger en PDF »** ouvre l'impression : « Enregistrer au format PDF » sur ordinateur ; sur iPad, Partager puis enregistrer ou envoyer. Le fichier est nommé « Demi-fond 3e - Modalités d'évaluation ».
- Des PDF prêts à envoyer (réglages par défaut) sont dans le dossier `modalites/`.
- **« ▶ Comprendre mon évaluation en vidéo »** (V37, espace élèves, carte « Mes modalités d'évaluation ») : ouvre la vidéo explicative du niveau choisi, dans une fenêtre avec lecteur (pause, plein écran), ou dans un nouvel onglet avec « Ouvrir en plein écran ». Les vidéos sont dans le dossier `videos/`, à côté de `index.html` (il faut les publier avec le site, par exemple sur GitHub Pages) :
  - 6e : `demi-fond-6e-comprendre-ma-note.mp4` (8 min 30) ;
  - 5e : `demi-fond-5e-comprendre-ma-note.mp4` (8 min 20, barèmes 5e, passage au 5 tours à 10'00 filles / 9'20 garçons) ;
  - 4e : `demi-fond-4e-comprendre-ma-note.mp4` (8 min 20) ;
  - 3e : `projet-beaugrand-3e-presentation.mp4` (2 min 40, présentation du projet Beaugrand : situations, 3000 m collectif, oral du brevet).

## Records de la promo (V19)
Pour mettre en avant les meilleures performances, toutes classes d'un même niveau confondues :
- **Épreuves retenues**, seulement des temps comparables, en course solo arrivée au bout et sans arrêt : 1 tour solo des tests de la leçon 1 (400 m, 3e), 4 tours (1600 m) et 5 tours (2000 m). **Filles et garçons séparés.** Le 3000 m collectif se court en équipe mixte : il a son propre record d'équipe.
- **Deux distinctions** : 🥇 « N°1 des 3e » = meilleure performance de l'année scolaire (du 1er août au 31 juillet, d'après la date de la leçon) parmi toutes les classes du niveau ; 🏆 « Record 3e » = meilleure performance toutes années confondues (apparaît dès qu'il existe des courses d'une autre année). Ex aequo au dixième près : les deux sont distingués. Depuis la V55, la médaille indique l'épreuve : « 🥇 N°1 des 4e · 5T », « ↑ Record perso · 4T » (1T = 1 tour, 4T = 4 tours, 5T = 5 tours).
- **↑ Record perso** : l'élève a battu son meilleur temps précédent sur la même épreuve. Cela valorise aussi ceux qui progressent, pas seulement les plus rapides.
- Où les voir : à côté du nom dans le bilan d'une course, sur la page de l'élève (« Meilleur·e de la promo »), et dans « Comparer les classes » > **Records de la promo** (tableau par niveau, choix de l'année).
- Les classes d'exemple ont leurs propres records et ne se mélangent jamais aux vraies classes.
- **Ne pas supprimer les classes des années passées** : ce sont elles qui alimentent les records « toutes années ». Toutes les classes doivent être sur le même code de synchronisation pour être comparées.

## Médailles de la leçon 1
Elles se donnent au **temps moyen du tour**, avec trois jeux de seuils (V20) :

| Or / Argent / Bronze / Chocolat | par défaut |
|---|---|
| Garçons | 1'05 / 1'10 / 1'15 / 1'20 |
| Filles | 1'12 / 1'18 / 1'24 / 1'30 |
| Mixtes (duo ou équipe qui mélange filles et garçons) | 1'09 / 1'14 / 1'20 / 1'25 |

Un duo ou une équipe uniquement de filles (ou de garçons) prend les seuils filles (ou garçons). Les seuils se règlent dans Réglages > « Leçon 1 : médailles », et sont rappelés au-dessus des 7 courses et sous le tableau des résultats.

## Impressions
Les impressions sont pensées pour le format A4.

| Document | Format | Contenu |
|---|---|---|
| Fiche enseignant de la leçon | A4 recto-verso | Recto : déroulé, équipes du 3000 m avec schéma de piste et postes, encadrés du fractionné. Verso : tableau des élèves (présence, projet, meilleur temps, temps visé, temps par tour, équipe et poste, groupe de fractionné, notes). |
| Fiches des groupes | Demi-A4 paysage recto-verso (2 par feuille) | Recto : postes du 3000 m avec schéma, puis temps à réaliser à chaque tour du 4/5 tours. Verso : fractionné du groupe (à faire, allure, vitesse, récupération, temps total, heures de passage). |
| Fiches élèves | Demi-A4 paysage | Bilan individuel : courses, échauffements, distance parcourue. |
| Diplôme | A4 paysage | Distance courue, avec une carte d'Île-de-France pour le parcours seul et une carte de France pour la classe (pays voisins en gris, coupés par le bord), au départ de Villemomble (seul nom en gras). De grandes villes sont placées comme repères. La ville atteinte est nommée sous la carte. Par défaut, un fond rouge très clair couvre la distance courue autour de Villemomble, sur le continent seulement (le Royaume-Uni et les îles restent hors zone, la mer les sépare). Le style « Simple » (trajet seul) reste disponible dans Réglages › Cartes du diplôme. **V47 : un point par leçon.** Sur les deux cartes, le trajet part de Villemomble vers la ville atteinte (la direction change d'un élève à l'autre) et sa longueur correspond toujours à la distance courue : chaque leçon y est marquée par un petit point, blanc puis noir en alternance, à la distance cumulée en fin de leçon ; la légende sous la carte donne le cumul (« L1 2,5 · L2 5,3 · L3 8,4 km »). La carte « seul » est à la même échelle pour toute la classe (cadre autour de Villemomble réglé sur la plus grande distance de la classe, au moins 5 km, repères pris parmi les villes proches), avec une barre d'échelle ; la carte de la classe aussi a sa barre d'échelle. **V48 : fond Plan IGN et villes leçon après leçon.** Les deux cartes gardent les repères de la V47 (zone rouge très claire, trajet, un point par leçon, Villemomble en gras, ville atteinte, échelle) sur un fond détaillé, le Plan IGN (villes, routes, parcs), en projection de Mercator. Les tuiles viennent de la Géoplateforme de l'IGN (data.geopf.fr, Licence Ouverte Etalab 2.0, gratuit, sans clé) : il faut internet au moment d'imprimer (le bouton Imprimer attend le chargement des cartes, 8 s au plus) ; hors ligne, la carte dessinée de la V47 reste visible dessous. Réglages › Cartes du diplôme : case « Fond détaillé Plan IGN » (cochée par défaut). En 6e, 5e et 4e (pas de bandeau record), le bas du diplôme liste, pour l'élève seul et pour la classe, la distance cumulée et la ville atteinte à la fin de chaque leçon (en gris quand la ville ne change pas) ; la légende sous les cartes est alors raccourcie. **V49 : aussi en 3e.** Le même tableau « leçon après leçon » (seul et classe) apparaît sur le diplôme des 3e, et le bandeau « Record battu / Record tenté » passe en dessous, sur une seule ligne. **V50 : sur téléphone.** Dans l'aperçu, la barre « Imprimer / Fermer » reste en haut sans recouvrir la feuille ; sur téléphone, le diplôme (A4 paysage) est réduit pour tenir en entier dans l'écran (on peut zoomer avec deux doigts). Les tuiles du Plan IGN de chaque carte sont assemblées en une seule image avant l'affichage et l'impression ; une tuile qui ne se charge pas correctement est écartée (la carte dessinée reste visible à sa place). En 3e, un bandeau « Record battu » ou « Record tenté » reprend le meilleur 3000 m collectif de l'élève : date, équipe et coéquipiers, temps, record de France féminin du 3000 m battu (et prochain défi : le record de Cassandre Beaugrand), ou temps qu'il fallait faire. |
| Fractionné | Fiches de groupe et synthèse | Grille des temps de passage. |

Pour une fiche recto-verso, imprimer en recto-verso, bord long, puis couper la feuille en deux.

> Dans l'aperçu Claude, l'impression et l'export de fichiers sont bloqués par le navigateur. Il faut ouvrir `index.html` directement pour imprimer ou exporter.

---

## Données
- Tout est enregistré dans le navigateur de l'appareil (localStorage). Deux onglets ouverts sur le même appareil restent synchronisés.
- **Réglages → Exporter toutes les données** crée une sauvegarde `.json`. **Importer** la restaure ou la transfère vers un autre appareil.
- Une fois le code de synchronisation saisi, chaque modification est envoyée à la base et apparaît en direct sur les autres appareils qui ont le même code. Chaque passage est enregistré sous sa propre clé, donc deux appareils qui écrivent en même temps ne s'écrasent pas.
- La copie locale sert de cache : l'application s'ouvre et s'affiche même sans réseau.

---

## Synchronisation entre appareils (Firebase)

La configuration du projet Firebase **eps-pasteur** est déjà intégrée dans `index.html`, dans le fichier `src/sync.js`. Il n'y a aucune clé à saisir :

```js
const FIREBASE_CONFIG = {
  apiKey: 'AIzaSyAJgRygktg-zkVSiTHgP2Co7AWb-E0I0Qw',
  authDomain: 'eps-pasteur.firebaseapp.com',
  databaseURL: 'https://eps-pasteur-default-rtdb.europe-west1.firebasedatabase.app',
  projectId: 'eps-pasteur',
  storageBucket: 'eps-pasteur.firebasestorage.app',
  messagingSenderId: '501398220240',
  appId: '1:501398220240:web:0e06218e46ff17932b5dd5',
  measurementId: 'G-NSN6T5X6WR',
};
```

Ces valeurs identifient le projet. Elles ne sont pas secrètes et peuvent figurer dans le fichier. Ce qui protège les données, ce sont les **règles de la base** et le **code de synchronisation**.

### Fonctionnement, sans compte utilisateur
- Aucun compte à créer. Chaque appareil se connecte automatiquement et de façon anonyme à Firebase.
- Les appareils sont reliés par un **code de synchronisation** d'au moins 6 caractères (par exemple `270620`, ou un code long créé par l'application, du type `EPS-7KQ2-M9XA-4TRD`). Tous les appareils qui saisissent le même code partagent les mêmes classes, modèles et réglages.
- Le code n'apparaît jamais dans la base : les données sont rangées sous `chronoDF/k…`, une empreinte SHA-256 du code, longue de 41 caractères. La règle « 12 caractères minimum » est donc toujours respectée, même avec un code court.
- **Compromis d'un code court.** Un code de 6 chiffres compte un million de possibilités. Quelqu'un qui aurait le fichier de l'application et beaucoup de temps pourrait les essayer. Un code plus long, avec des lettres, rend cela impossible en pratique.
- Sans le code exact, on ne peut ni lire ni écrire. La liste des codes n'est pas consultable, car `chronoDF` n'est pas lisible en entier.
- Le code est mémorisé sur l'appareil : à chaque ouverture, la synchronisation reprend seule.
- À la première synchronisation d'un appareil, ses classes absentes de la base y sont envoyées, sans rien écraser. Ensuite, la base fait foi.
- Les classes d'exemple restent sur l'appareil : elles ne sont jamais envoyées.
- Sans réseau, on continue à saisir. Les modifications partent dès le retour de la connexion, à condition de ne pas recharger la page entre-temps.
- Le code est la clé d'accès aux données des élèves : il ne faut pas le donner aux élèves ni le diffuser. En cas de doute, on crée un nouveau code. On peut ensuite effacer l'ancien dossier dans la console.

### Mise en place, à faire une seule fois dans la console Firebase
1. **Vérifier l'adresse de la base.** Dans *Realtime Database*, onglet *Données*, l'adresse affichée en haut doit être `https://eps-pasteur-default-rtdb.europe-west1.firebasedatabase.app`. Si elle est différente, la remplacer dans `src/sync.js`.
2. **Activer la connexion anonyme.** Dans *Authentication*, cliquer sur *Commencer*. Dans *Sign-in method*, choisir *Anonyme*, l'activer et enregistrer.
3. **Ajouter les règles.** Dans *Realtime Database*, onglet *Règles*, ajouter le bloc `chronoDF` ci-dessous, puis cliquer sur *Publier*.

   > **Précaution.** La base eps-pasteur contient déjà d'autres applications : `gym_class_members`, `gym_classes`, `gym_connections`, `gym_jury`, `gym_lecons`, `gym_presence`, `gym_students`, `gym_sync` et `regiePerche`. Il ne faut pas supprimer leurs règles. En revanche, aucune règle `".read": true` ou `".write": true` ne doit rester à la **racine**. Dans Firebase, une permission accordée à la racine s'applique à toute la base, y compris à `chronoDF`, et ne peut pas être retirée plus bas. Les autres applications gardent donc leurs droits **chemin par chemin**, comme dans l'exemple :

   ```json
   {
     "rules": {
       "chronoDF": {
         "$code": {
           ".read": "auth != null && $code.length >= 12",
           ".write": "auth != null && $code.length >= 12"
         }
       },
       "gym_class_members": { ".read": true, ".write": true },
       "gym_classes":       { ".read": true, ".write": true },
       "gym_connections":   { ".read": true, ".write": true },
       "gym_jury":          { ".read": true, ".write": true },
       "gym_lecons":        { ".read": true, ".write": true },
       "gym_presence":      { ".read": true, ".write": true },
       "gym_students":      { ".read": true, ".write": true },
       "gym_sync":          { ".read": true, ".write": true },
       "regiePerche":       { ".read": true, ".write": true }
     }
   }
   ```
   Les lignes `gym_…` et `regiePerche` reprennent les droits ouverts de ces applications tels quels. Si l'une d'elles a déjà des règles plus précises, garder les siennes. Pour vérifier, l'onglet *Règles* propose un *Simulateur* : une lecture de `/chronoDF` sans authentification doit être refusée.

### Utilisation
1. Mettre `index.html` en ligne, de préférence à une adresse https. Le plus simple :
   - **GitHub Pages** : créer un dépôt, y déposer `index.html`, puis activer *Settings › Pages* sur la branche `main`.
   - ou **Firebase Hosting**, dans le même projet eps-pasteur.
2. **Saisir le code sur chaque appareil**, en commençant par celui qui contient déjà les classes. Deux façons :
   - **Accès rapide** : toucher **5 fois de suite** le titre en haut de l'écran (« Chrono Demi-fond »), saisir le code, puis **Valider**.
   - ou **Réglages**, puis **Synchronisation entre appareils** : saisir le code, ou **Créer un code** pour en générer un long.
   La même fenêtre permet d'arrêter la synchronisation sur l'appareil.
4. Le bandeau en haut à droite indique *Synchronisé*, *Hors ligne (en attente)*, *Accès refusé* ou *Erreur de synchro*. Un clic sur le bandeau propose de repasser dans l'espace élèves (avec ou sans verrouillage) ou d'ouvrir les réglages.

### Tester
1. Saisir le même code sur deux appareils.
2. Sur l'un, créer une leçon ou toucher un élève à l'appel : le changement apparaît sur l'autre en une ou deux secondes.
3. Lancer une course et pointer les passages sur les deux appareils en même temps : tous les passages sont conservés.

> Dans l'aperçu Claude, les connexions vers Firebase sont bloquées. La synchronisation se teste depuis l'adresse d'hébergement, ou depuis `index.html` ouvert directement.

---

## Terrain animé (V52)
Pendant le 4/5 tours, le 3000 m, le relais, la leçon 1 et le fractionné, un terrain coupé en 4 (tablette au milieu d'une ligne droite, cages de foot = 100 m et 300 m, en face = 200 m) montre où sont les coureurs. Il se met à jour à chaque passage touché.
- **Numéros** : un numéro par élève (4/5 tours), une pastille de la couleur de l'équipe pour le témoin (3000 m, relais), une pastille par groupe au fractionné (« R » pendant la récupération).
- **Trois modes** (côté enseignant, gardés sur l'appareil) :
  - *Vitesse courue* : le numéro avance à la vitesse de son dernier passage (avant le 1er passage : à l'allure du projet) et s'arrête juste avant la tablette tant que le passage n'est pas touché.
  - *Projet* : le numéro avance à l'allure du temps visé (4/5 tours) ou du programme (fractionné).
  - *Les deux* (par défaut) : plein = vitesse courue, pointillé = projet.
  Au 3000 m et au relais, qui n'ont pas de temps visé par équipe, seule la vitesse courue est montrée.
- **Contour** : allure au dernier passage (mêmes couleurs et seuils que les messages : ±5 s / ±10 s), ou ponctualité au fractionné (±10 s / ±20 s).
- **Repères orange** : au 4/5 tours, « F10 » et « G10 » courent à l'allure qui donne 10/20 aux filles et aux garçons (barème du niveau de la classe, 4 ou 5 tours au choix) ; au 3000 m, « CB » à l'allure du record de Cassandre Beaugrand, puis « 3 pts », « 2 pts » et « 1 pt » à l'allure limite de chaque note (barème des Réglages). Un bouton les masque.
- **Observateur** : le terrain s'affiche aussi sur la tablette confiée aux élèves, en vitesse courue seulement, sans repères.
- « Masquer » replie le terrain (par exemple sur un petit téléphone) ; « Afficher le terrain animé » le rouvre.

### Revoir sa course en mode fantôme (fiche élève, V52)
Sur la fiche de l'élève, « Revoir ma course en mode fantôme » rejoue une de ses courses sur le terrain (4/5 tours, 3000 m, relais, leçon 1), à la vitesse de chaque tour, avec un fantôme en même temps : une autre de ses courses de même distance (par défaut la précédente), son projet, le repère 10/20 (4/5 tours) ou le record et les repères de points (3000 m). Le centre du terrain indique l'écart (« 12 m devant le fantôme »). Lancer, pause, recommencer, vitesse ×1, ×5, ×10, ×20 ou ×50 (V54), et une réglette pour avancer dans la course. L'animation suit le temps réel de la course : en ×1, une seconde à l'écran = une seconde de course ; entre deux passages devant la tablette, l'élève avance à la vitesse de ce tour.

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
    ├── obs.js         élèves observateurs (échauffement, courses, fractionné) : mode observateur, comparaison, précision de l'élève
    ├── frac.js        fractionné
    ├── fracchart.js   graphique vitesses et ponctualité, banque de programmes, nouvelle séance (V45)
    ├── out.js         retirer un élève qui n'a pas fait la situation (V44) ; relais : retirer avant le départ
    ├── stats.js       statistiques, évaluation, fiches élèves, diplômes, réglages
    ├── lessonprint.js fiches de leçon (enseignant et groupes)
    ├── modalites.js   document élève des modalités d'évaluation (PDF)
    ├── eleves.js      accueil commun, verrou de l'espace enseignant, espace élèves
    ├── terrain.js     terrain animé des courses et du fractionné, « attendu dans », mode fantôme (V52)
    └── sync.js        synchronisation Firebase (configuration, connexion anonyme, code, envoi et réception)
```

Après une modification dans `src/`, créer un dossier `dist/` à côté de `build.sh`, puis lancer `bash build.sh`. Il génère `dist/index.html`, qui remplace `index.html`, et `dist/artifact.html`, la version pour l'aperçu Claude. Le code est en JavaScript sans dépendance ni framework.

---

## Records de France du 3000 m (diplôme des 3e)
La liste se trouve au début de `src/stats.js` (`FR_RECORDS`). Elle contient pour l'instant deux records vérifiés : Bouchra Ghézielle, 8'35"41 (2005), et Cassandre Beaugrand, 8'32"86 (2026). Pour compléter avec la chronologie d'athle.fr (https://www.athle.fr/contenu/chronologie-des-record-de-france/869), ajouter une ligne `{ t: secondes, who: 'Nom', year: année }` par record.

## Versions
- `index.html` et `README.md` sont toujours la version à jour.
- Les anciennes versions sont archivées dans ce dossier sous les noms `Projet Beaugrand_Vx_index.html` et `Projet Beaugrand_Vx_README.md`, où x est le numéro de version.
- Version actuelle : 56 (Statistiques de la classe : onglet Diplômes, données de chaque élève, tous les diplômes d'un coup en PDF, tableau CSV).
- V55 (tri « Ordre d'arrivée », colonne Vitesse en km/h ; médailles de record avec 1T / 4T / 5T : « N°1 des 4e · 5T »).
- V54 (mode fantôme : vitesse ×50, animation qui reste en phase avec le temps de course même sur un appareil lent).
- V53 (4/5 tours : trier les résultats par vitesse, ordre alphabétique, régularité ou progression).
- V52 (terrain animé pendant les courses et le fractionné, en vitesse courue, projet ou les deux, avec repères orange 10/20 et points du 3000 m ; « attendu dans / depuis » sur chaque tuile, observateurs compris ; fiche élève : revoir sa course en mode fantôme).
- V51 (la page défile pendant le glisser-déposer d'un élève).
- V50 (aperçu d'impression sur téléphone : la barre Imprimer / Fermer ne cache plus le haut de la feuille, le diplôme tient en entier dans l'écran, les tuiles du Plan IGN sont assemblées en une seule image par carte, une tuile mal chargée est écartée).
- V49 (diplôme des 3e : villes atteintes leçon après leçon, seul et classe, puis bandeau record compact en dessous).
- V48 (diplôme : fond Plan IGN sous les repères de la V47, repli sur la carte dessinée hors ligne ; en 6e, 5e et 4e, villes atteintes leçon après leçon pour l'élève et pour la classe ; réglage du fond dans Réglages).
- V47 (observateurs : un élève absent ne peut pas être proposé ; un élève présent et apte choisi comme observateur est retiré de la situation, et remis s'il ne l'est plus ; diplôme : un point blanc ou noir par leçon sur le trajet, trajet à l'échelle de la distance courue, même échelle pour toute la classe).
- V46 (fractionné : chaque groupe peut compter ou non dans l'évaluation ; le graphique s'ouvre avec un bouton ; notes 4 / 5 tours si la vitesse était tenue, dans le graphique (groupe et élève) et dans le résumé des groupes à la création).
- V45 (fractionné : chaque programme s'enregistre séparément dans la banque, un seul, plusieurs ou tous ; nouvelle séance composée en cochant des programmes ; graphique des vitesses et de la ponctualité pendant la séance et dans le récapitulatif).
- V44 (retirer un élève qui n'a pas fait la situation, à la fin de l'échauffement, du 4/5 tours, du 3000 m, du relais, de la leçon 1 et du fractionné ; relais : retirer un élève avant le départ, équipes refaites).
- V43 (onglet Leçons de la classe : bouton « 📝 Imprimer les fiches de suivi », fiches préremplies de toute la classe).
- V42 (élèves observateurs pour toutes les situations : 4/5 tours, 3000 m, relais, leçon 1 et fractionné ; sur téléphone, le bandeau ne garde que le bouton « Confier cet appareil aux observateurs »).
- V41 (QR code sous la note estimée de la fiche de suivi, vers l'espace élèves ; adresse réglable).
- V40 (fiche de suivi demi-page A4 paysage recto-verso, 2 par feuille, projet de course intégré au tableau du 4/5 tours, impression préremplie par l'enseignant ; espace élèves : règle de l'échauffement et bloc aménagement retirés).
- V39 (espace élèves allégé : échauffement, 4/5 tours (note + palier suivant), fractionné et aménagement sans texte d'explication ; fractionné : nouveau profil « Constamment très en retard ou très en avance » = 0/2 ; animation du fractionné sur un terrain coupé en 4 : départ à la tablette, cages de foot = 100 m et 300 m, en face = 200 m, distances de 100 à 800 m ; fiche élève demi-page en cours de validation, propositions dans `propositions/`).
- V38 (espace élèves en grandes cases-boutons, échauffement par leçons et arrêts, fractionné par profil de ponctualité + animation, fiche de suivi PDF ; récupération en secondes au fractionné ; modèles de groupe ; relais à distance réglable pour tous les niveaux, dans les statistiques).
- V37 (bouton « Comprendre mon évaluation en vidéo » dans l'espace élèves, une vidéo par niveau dans `videos/` ; vidéo 5e créée).
- V36 (onglet Évaluation : « Tous sauf les 2 moins bons » pour les échauffements, et « Sans la moins bonne / sans les 2 moins bonnes séances » pour le fractionné, aussi dans les modalités).
- V35 (ordre des situations imposé dans la leçon ; absents et inaptes retirés automatiquement du 4/5 tours pas encore parti, des relais au départ et des groupes de fractionné).
- V34 (fractionné : récup active = distance à parcourir pendant la récup, marche permise pour rejoindre la ligne, passage à l'heure s'il a lieu dans le temps de récup ; modifier le travail d'un groupe après coup avec recalcul ; rectifier les jugements passage par passage ou « ne compte pas » ; « 30 » en récupération = 30 s).
- V33 (plusieurs élèves observateurs pour une même tablette ; observateurs de la situation nommés avant le tableau ; colonnes « Prof » et « Observateurs »).
- V32 (double saisie de l'échauffement : tablette confiée à un élève observateur et verrouillée, saisie de l'enseignant en parallèle sur le téléphone, tableau comparatif avec écarts surlignés et choix de la saisie qui compte, précision de l'élève observateur sur sa fiche).
- V31 (bouton « Renommer la leçon » : un nom au choix à la place de « Leçon N », partout dans l'application et sur les fiches).
- V30 (croix rouge pour les élèves asthmatiques, avec arrêts autorisés ou effort réduit au choix de l'enseignant à chaque échauffement ; même calcul aménagé au 4/5 tours pour aménagement et/ou asthme ; note de projet au 4/5 tours possible pour tous, 2 pts sur 10, option de l'onglet Évaluation ; coureur aménagé retiré de l'animation du 3000 m).
- V29 (aménagements revus : échauffement même durée avec zone de marche ; 4/5 tours moitié performance, moitié projet, ½ point par 8 s d'écart ; 3000 m relais réduits de 20 % regagnés en marchant, dans l'animation et les positionnements ; plus de rôle coach/chrono).
- V28 (croix de pharmacie verte à côté des élèves aménagés, partout dans l'application).
- V27 (aménagements pour raison(s) médicale(s) : onglet Aménagements, durée d'échauffement réduite, marches tolérées, barème décalé, rôle au 3000 m, raison d'arrêt médicale ; prise en compte dans l'espace élèves).
- V26 (passage au 5 tours dès 12/20 au 4 tours, pour tous, avec le temps du barème selon le niveau et le sexe ; modalités et PDF mis à jour).
- V25 (échauffement : état de l'élève et note entre parenthèses ; distance exacte en décimal, en tours, km ou mètres ; refaire un échauffement dans la même leçon, avec une autre durée possible).
- V24 (marge d'adaptation de 20 % sur la ponctualité ; « Préparer mon 3000 m » avec schéma animé des postes ; choix du calcul du 4/5 tours dans l'auto-évaluation ; impression de la page d'auto-évaluation ; cases alignées).
- V23 (le bouton de synchronisation de l'espace enseignant propose de repasser dans l'espace élèves, avec ou sans verrouillage).
- V22 (accueil commun ; espace enseignant verrouillé par le code de synchronisation, mémorisé sur l'appareil ; espace élèves par niveau : barèmes, PDF, préparation de l'allure, estimation de la note).
- V21 (modalités d'évaluation par niveau depuis l'accueil, téléchargeables en PDF pour les élèves ; PDF prêts dans modalites/).
- V20 (seuils de médailles de la leçon 1 séparés garçons, filles et mixtes).
- V19 (bouton « Modifier les temps » dans le bilan d'une course ; records de la promo filles / garçons : N°1 de l'année, record toutes années, record perso ; tableau des records dans « Comparer les classes » ; saisie des temps avec dixièmes 1'11"4).
- V18 (vitesse d'échauffement par élève : moyenne de ses échauffements comptés, sinon 7 km/h).
- V17 (distance de l'échauffement avec tours comptés ou théoriques ; raisons de non-arrivée au 4/5 tours, « s'est arrêté » = 0 ; rectifications en course : tour oublié, mauvais élève touché, arrivée manquée, alerte « tour oublié ? » ; moyenne de la classe dans les bilans ; notes exactes au centième).
- V16 (diplôme : carte de France avec pays voisins pour la classe ; bandeau record du 3000 m pour les 3e).
- V15 (diplôme : zone parcourue par défaut, point blanc de la prochaine ville retiré, carte d'Europe pour la classe avec îles hors zone).
- V14 (diplôme : petits points des villes traversées retirés ; deux styles de carte au choix dans Réglages, « Simple » ou « Avec zone parcourue »).
- V13 (cartes du diplôme : seul Villemomble est écrit en gras, grandes villes en repère ; bouton « Supprimer la classe », avec annulation possible pendant quelques secondes).
- V12 (5 touches sur le titre pour saisir le code, codes courts acceptés et stockés sous forme d'empreinte ; élèves limités au prénom, à l'initiale et au sexe ; motif d'arrêt « Menstruation » retiré).
- V11 : synchronisation sans compte (connexion anonyme et code de synchronisation).
- V10 : synchronisation Firebase avec compte e-mail, configuration du projet eps-pasteur intégrée.
- V9 : création de modèles de fractionné depuis l'accueil.
