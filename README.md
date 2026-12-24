<p align="center">
  <img src="docs/assets/icone.png" alt="IA24, De Zéro à Héros en 24 étapes" width="150">
</p>

<h1 align="center">IA24 · Bonus : faire parler les données</h1>

<p align="center"><strong>Six jours pour créer vos propres outils avec l’IA.</strong></p>

<p align="center">Les notebooks de secours du bonus de <a href="https://www.buschini.com/zero-to-hero/">De Zéro à Héros en 24 étapes</a>, la formation gratuite à l’IA de buschini.com : six petits outils écrits en Python et testés, qui interrogent des données publiques françaises et s’ouvrent en un clic dans Google Colab, sans rien installer.</p>

<p align="center">
  <a href="https://www.buschini.com/zero-to-hero/"><img src="https://img.shields.io/badge/cours-buschini.com%2Fzero--to--hero-18181b?style=flat-square" alt="Le cours sur buschini.com"></a>
  <img src="https://img.shields.io/badge/Google%20Colab-sans%20installation-18181b?style=flat-square&logo=googlecolab&logoColor=white" alt="Google Colab, sans installation">
  <img src="https://img.shields.io/badge/donn%C3%A9es-publiques%2C%20sans%20cl%C3%A9-18181b?style=flat-square" alt="Données publiques, sans clé ni inscription">
  <img src="https://img.shields.io/badge/gratuit-cours%20et%20Colab-18181b?style=flat-square" alt="Le cours et Colab sont gratuits">
  <img src="https://img.shields.io/badge/langue-fran%C3%A7ais-18181b?style=flat-square" alt="En français">
  <img src="https://img.shields.io/github/last-commit/nj376/ia24-bonus?style=flat-square&color=18181b&label=derni%C3%A8re%20mise%20%C3%A0%20jour" alt="Dernière mise à jour">
</p>

<p align="center"><a href="#pourquoi-ce-dépôt-">Pourquoi ce dépôt</a> · <a href="#les-six-notebooks">Les six notebooks</a> · <a href="#démarrer">Démarrer</a> · <a href="#ce-que-contient-un-notebook">Contenu</a> · <a href="#prudence">Prudence</a> · <a href="#fonctionnement">Fonctionnement</a> · <a href="#contribuer">Contribuer</a></p>

<p align="center"><img src="docs/assets/carte-stations.jpg" alt="Le bonus 3 : les stations-service autour de Versailles sur le Plan IGN, en vert, orange et rouge selon leur prix" width="100%"></p>

<p align="center"><em>Le bonus 3 : les stations les moins chères autour de Versailles, sur le Plan IGN, le 24 décembre 2026.</em></p>

---

> Ce dépôt est une **copie publique**. Les notebooks sont écrits et testés dans le dépôt de travail du cours, puis déposés ici une fois prêts. Les propositions (issues, pull requests) sont les bienvenues ; elles sont reportées à la main dans le dépôt de travail.

## Qu’est-ce que ce bonus ?

De Zéro à Héros en 24 étapes a d’abord été un calendrier de l’Avent de l’IA : une étape chaque matin, du 1er au 24 décembre 2026, pour comprendre ce que fait une IA, s’en servir avec méthode et construire son assistant sur mesure. Le parcours reste en ligne, gratuit, sans rien à installer.

Le bonus le prolonge du 26 au 31 décembre, sur un autre terrain : faire fabriquer par son assistant un petit programme qui répond à une question de la vie courante. Où faire le plein le moins cher ? Où recharger sa voiture ? Combien vaut le mètre carré dans ma commune ? Chaque jour, le lecteur colle une demande dans Claude, récupère le code et le fait tourner dans [Google Colab](https://colab.research.google.com/), un service gratuit qui exécute du Python dans le navigateur. Les réponses viennent de données publiques, ouvertes à tous, sans clé ni inscription.

Le bonus est en français, et ses outils travaillent sur des données françaises.

## Pourquoi ce dépôt ?

Faire écrire un programme par une IA quand on n’a jamais programmé, c’est grisant… tant que ça marche. Il suffit pourtant d’un guillemet perdu au copier-coller, d’une réponse de Claude un peu différente de la mienne, ou d’un service public qui fait la sieste, pour que la séance s’arrête net sur un message rouge. Le débutant en conclut que « ce n’est pas pour lui ». C’est précisément la conclusion que ce parcours veut éviter.

Chaque étape a donc son filet : un notebook que j’ai écrit, testé, et qui fait ce que la page promet. Il sert à trois moments.

- **Avant →** « Essayez l’outil » : on voit le résultat avant de le fabriquer, on sait où l’on va.
- **Pendant →** si votre version coince, la mienne tourne, et « Si quelque chose coince » donne la phrase à coller dans Claude pour comprendre l’erreur.
- **Quand le service ne répond pas →** l’« Exemple enregistré » montre un résultat relevé en décembre 2026, pour suivre l’étape malgré tout.

**Pourquoi sur GitHub.** Google Colab sait ouvrir un notebook rangé dans un dépôt GitHub public : un lien suffit, sans téléchargement ni compte GitHub. Ce dépôt existe pour ça, et ne contient que ces six fichiers.

**Pourquoi public.** Les pages du cours ne montrent pas le code : on y apprend à dire ce qu’on veut, à lire un résultat et à s’en méfier, pas à décortiquer du Python. Le code n’est pas caché pour autant. Il est ici, lisible par tous. Un notebook s’exécute avec votre compte Google : vous avez le droit de savoir ce qu’il fait avant de cliquer sur ▶. Un cours qui apprend à vérifier ce que dit une IA ne peut pas demander qu’on exécute les yeux fermés.

**Pourquoi un dépôt à part.** Les données publiques changent. La nomenclature des activités d’entreprise, par exemple, change le 1er janvier 2027. Quand un outil cessera de répondre, c’est ici qu’il sera réparé, et le lien des pages du cours n’aura pas à bouger.

*Philippe*

## Les six notebooks

| | Jour | L’outil | Les données | Ouvrir |
| --- | --- | --- | --- | --- |
| **B1** | 26 déc. | **Mon premier programme.** Combien de jours avez-vous vécus, quel jour de la semaine êtes-vous né ? | Aucune : un calcul sur une date | [![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nj376/ia24-bonus/blob/main/B1_mon_premier_programme.ipynb) |
| **B2** | 27 déc. | **Le plein le moins cher près de chez moi.** Les dix stations les moins chères autour d’une ville, pour un carburant. | [Prix des carburants, flux instantané](https://www.data.gouv.fr/datasets/prix-des-carburants-en-france-flux-instantane-v2-amelioree) ; géocodage de la Géoplateforme (IGN) | [![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nj376/ia24-bonus/blob/main/B2_le_plein_le_moins_cher.ipynb) |
| **B3** | 28 déc. | **La même chose, sur une carte.** Toutes les stations du rayon, en vert, orange et rouge selon leur prix. | Les mêmes, plus le fond de carte Plan IGN | [![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nj376/ia24-bonus/blob/main/B3_la_carte_des_stations.ipynb) |
| **B4** | 29 déc. | **Les bornes de recharge.** Les stations et points de recharge autour d’une ville, sur une carte. | [Base nationale des points de recharge](https://www.data.gouv.fr/datasets/685965d0ab901919e14a4a1b) ; Plan IGN | [![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nj376/ia24-bonus/blob/main/B4_les_bornes_de_recharge.ipynb) |
| **B5** | 30 déc. | **L’immobilier dans ma commune.** Le prix médian au mètre carré et sa tendance depuis cinq ans. | [Statistiques DVF](https://www.data.gouv.fr/fr/datasets/statistiques-dvf/) | [![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nj376/ia24-bonus/blob/main/B5_immobilier_dans_ma_commune.ipynb) |
| **B6** | 31 déc. | **La fiche express d’une entreprise.** Activité, siège, effectif, chiffres et fonctions des dirigeants, avant un rendez-vous. | [API Recherche d’entreprises](https://www.data.gouv.fr/dataservices/api-recherche-dentreprises) | [![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nj376/ia24-bonus/blob/main/B6_fiche_express_entreprise.ipynb) |

Chaque étape du cours, sur [buschini.com](https://www.buschini.com/zero-to-hero/#partie-5), explique ce que fait l’outil, donne la demande à coller dans Claude et le lien vers son notebook. Les pages paraissent une par une, à 6 h, du 26 au 31 décembre 2026.

<p align="center"><img src="docs/assets/carte-bornes.jpg" alt="Le bonus 4 : les bornes de recharge autour de Versailles sur le Plan IGN" width="100%"></p>

<p align="center"><em>Le bonus 4 : 105 stations et 417 points de recharge à 5 km de Versailles, le 24 décembre 2026.</em></p>

## Démarrer

| Vous êtes... | Commencez par | À savoir |
| --- | --- | --- |
| Lecteur du cours | La page « Ouvrir Google Colab, en cinq minutes », puis l’étape du jour sur [buschini.com](https://www.buschini.com/zero-to-hero/#partie-5) | Un compte Google suffit, rien à installer |
| Curieux, sans suivre le cours | Le badge « Open in Colab » d’un notebook, ci-dessus | Commencez par B1, le plus simple |
| Quelqu’un qui a repéré une erreur | Une issue sur ce dépôt | Voir [Contribuer](#contribuer) |

### Ouvrir un notebook en trois gestes

**1. Ouvrez-le.** Cliquez sur le lien de l’étape, ou sur un badge « Open in Colab » ci-dessus. Colab peut vous prévenir que ce notebook ne vient pas de Google. C’est exact : il vient de moi.

**2. Lancez l’outil.** Choisissez vos réglages dans le petit formulaire, puis cliquez sur ▶ à gauche de la cellule. Le premier lancement est lent, parfois plus d’une minute : Colab vous prépare un ordinateur à distance.

**3. Gardez-le, si vous voulez.** Vous pouvez tout essayer sans risque : l’original ne bouge pas. Pour conserver votre version, cliquez sur **Copier sur Drive**. La copie est à vous.

### Prérequis

| Il vous faut | Pour |
| --- | --- |
| Un compte Google | Utiliser Google Colab (gratuit) |
| Un navigateur web, sur ordinateur de préférence | Passer d’un onglet à l’autre et copier du texte |
| Un compte Claude | Fabriquer l’outil vous-même, à partir de la demande du cours. Les notebooks de secours, eux, n’en ont pas besoin |

Les bibliothèques Python utilisées (`requests`, `pandas`, `folium`, `plotly`) sont déjà présentes dans Colab : rien à installer.

## Ce que contient un notebook

*Le même plan, d’un jour à l’autre.*

- **Essayez l’outil →** l’outil prêt à servir, avec un petit formulaire (une ville, un rayon, un carburant, un nom d’entreprise…).
- **Exemple enregistré →** un résultat relevé en décembre 2026, avec la carte pour B3 et B4, à consulter si le service public ne répond pas.
- **Comprendre ce que vous voyez →** ce que disent les chiffres, et ce qu’ils ne disent pas.
- **À vous : fabriquez-le avec Claude →** la demande complète, à coller dans une conversation. C’est elle, plus que le code, qu’il faut garder.
- **Comprendre sans programmer →** une phrase pour que Claude explique le programme en cinq étapes, sans jargon.
- **Le défi du jour →** une retouche à demander, une seule, pour aller plus loin.
- **Si quelque chose coince →** la phrase à coller avec le message d’erreur.

B1 ajoute une cellule **cassée exprès**, à réparer : lire une erreur, demander, corriger, c’est ce que font les professionnels toute la journée.

## Prudence

- **Aucun de ces notebooks ne demande l’accès à votre Google Drive.** Si un message vous le demande, refusez.
- **Ne tapez jamais de mot de passe** dans une cellule, ni dans Claude.
- **Avant de partager votre notebook, relisez-le.** Tout ce qui y est écrit part avec lui : n’y laissez pas votre adresse exacte.
- **B6 laisse volontairement de côté** les dates de naissance, l’adresse des entrepreneurs individuels et le nom des dirigeants dans le texte à copier : l’outil sert à préparer un rendez-vous professionnel, pas à se renseigner sur la vie des gens.
- **Les résultats sont pédagogiques.** Le prix affiché à la pompe fait foi ; B5 ne constitue pas une estimation immobilière ; pour une décision importante, vérifiez auprès des registres officiels.

## Fonctionnement

```text
┌──────────── Dépôt de travail du cours · privé, non inclus ─────────────┐
│  Textes des étapes, notebooks en préparation, tests de l’auteur        │
└────────────────────────────────────────────────────────────────────────┘
        │
        │  notebook testé, exemple enregistré, cellules de l’auteur retirées
        ▼
┌──────────────────── Ce dépôt · public, six notebooks ──────────────────┐
│  B1_mon_premier_programme.ipynb … B6_fiche_express_entreprise.ipynb    │
└────────────────────────────────────────────────────────────────────────┘
        │                                         ▲
        │  colab.research.google.com/github/…     │  lien « notebook de secours »
        ▼                                         │
┌─────────── Google Colab ───────────┐   ┌──── buschini.com/zero-to-hero ────┐
│  Le notebook tourne sur une        │   │  Une page par étape : l’outil,    │
│  machine de Google, avec le        │   │  la demande à coller dans Claude, │
│  compte Google du lecteur          │   │  le lien vers le notebook         │
└────────────────────────────────────┘   └───────────────────────────────────┘
        │
        │  requêtes publiques, sans clé ni inscription
        ▼
┌──────────────────────────── Données publiques ─────────────────────────┐
│  data.gouv.fr · data.economie.gouv.fr · Géoplateforme et Plan IGN      │
│  API Recherche d’entreprises                                           │
└────────────────────────────────────────────────────────────────────────┘
```

| Élément | Rôle |
| --- | --- |
| **Notebooks** (`*.ipynb`) | L’outil, l’exemple enregistré et les exercices de chaque étape |
| **Google Colab** | Exécute le notebook dans le navigateur, sur une machine de Google |
| **Données** | Services publics ouverts, interrogés à chaque lancement, sans clé |
| **Cartes** | [folium](https://python-visualization.github.io/folium/), sur le fond Plan IGN |
| **`docs/assets/`** | Les images de ce README |

Les adresses des notebooks ne changent pas : une correction remplace le fichier sous le même nom, et le lien des pages du cours reste valable.

## Contribuer

Remarques et corrections sont les bienvenues, en particulier :

- **Un outil qui ne répond plus →** un service public a pu changer d’adresse ou de format. Une issue avec le message d’erreur suffit.
- **Un résultat qui vous semble faux →** indiquez la ville ou l’entreprise testée, et ce que vous attendiez.
- **Issues et pull requests →** à ouvrir sur ce dépôt. Elles sont reportées à la main dans le dépôt de travail du cours.

Le cours lui-même, ses textes et ses exercices, se lit sur [buschini.com/zero-to-hero](https://www.buschini.com/zero-to-hero/).
