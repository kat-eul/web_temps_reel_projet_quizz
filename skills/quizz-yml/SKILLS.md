---
name: quiz-yml
description: Crée des fichiers quiz.yml valides pour la plateforme Quizz (quiz en temps réel). À utiliser dès que l'utilisateur demande un quiz, des questions de quiz, un questionnaire pour une soirée, un jeu-questionnaire, ou un fichier .quiz.yml à importer dans une salle.
---

# Créer un fichier quiz.yml pour Quizz

Ce skill produit un fichier YAML décrivant un quiz. Le fichier est collé dans le champ « Quiz (YAML) » lors de la création d'une salle. Le serveur le valide : un fichier invalide est refusé avec la liste des erreurs. Il faut donc respecter le schéma exactement.

## Structure générale

```yaml
quiz:
  title: "Titre du quiz"            # obligatoire
  description: "Description"        # optionnel

teams:
  enabled: false                    # toujours false

questions:                          # au moins une question
  - id: q1                          # optionnel, recommandé
    title: "Énoncé de la question"  # obligatoire
    points: 1                       # optionnel, défaut 1, nombre positif
    media:                          # optionnel
      type: image
      url: "https://..."
    answer:                         # obligatoire
      mode: boolean                 # boolean | choice | text | number
      value: true
```

Règles générales :

- `teams.enabled` doit toujours être `false`. Le mode équipes n'est pas disponible.
- Le fichier ne doit pas dépasser 32 Ko. Pour un quiz normal, ce n'est jamais un problème.
- Écris le YAML en UTF-8 avec les accents français. Mets les textes entre guillemets doubles dès qu'ils contiennent `:`, `#`, `&`, `!` ou un guillemet.
- Mets les réponses entre guillemets pour éviter les problèmes de typage YAML (par exemple `"1"` plutôt que `1`).

## Identifiants des questions

- Donne un `id` unique à chaque question (`q1`, `q2`, `q3`…). Si tu l'omets, il est généré à partir de la position, mais un id explicite rend le fichier plus lisible.
- Deux questions ne doivent jamais avoir le même `id`. Le moteur stocke les réponses par identifiant, et un doublon fausserait les résultats. Ce doublon n'est pas détecté à la validation.

## Points

- `points` est un nombre strictement positif. Il vaut 1 par défaut.
- Utilise des valeurs cohérentes avec la difficulté (1 pour une question facile, 2 ou 3 pour une question plus difficile). Ne mets jamais 0 ni une valeur négative.

## Médias (optionnels)

Un média s'ajoute à n'importe quelle question, quel que soit le format de réponse. Trois types sont acceptés. L'URL doit obligatoirement commencer par `https://`. Les fichiers locaux ne sont pas acceptés (pas de `source:`).

```yaml
# Image
media:
  type: image
  url: "https://exemple.com/photo.jpg"

# Audio
media:
  type: audio
  url: "https://exemple.com/extrait.mp3"

# Vidéo YouTube, avec un point de départ optionnel en secondes entières
media:
  type: youtube
  url: "https://www.youtube.com/watch?v=VIDEO_ID"
  clip:
    start: 35
```

Pour YouTube, `clip.start` est un entier positif ou nul, en secondes. Le bloc `clip` est optionnel.

## Formats de réponse

Chaque question a exactement un bloc `answer`, avec un `mode` parmi quatre valeurs.

### boolean : vrai ou faux

```yaml
answer:
  mode: boolean
  value: true      # ou false
```

### choice : choix parmi des options

```yaml
answer:
  mode: choice
  multiple: false          # optionnel, défaut false
  options:
    - text: "Réponse A"
      correct: true
    - text: "Réponse B"
      correct: false
    - text: "Réponse C"
      correct: false
```

- Il faut au moins 2 options.
- Il faut au moins une option avec `correct: true`.
- `correct` vaut `false` par défaut, mais écris-le explicitement pour rendre le fichier lisible.
- Avec `multiple: true`, plusieurs options peuvent être correctes. Le joueur doit cocher exactement l'ensemble des bonnes réponses : une bonne réponse manquante ou une mauvaise cochée fait échouer la question.
- Le texte de chaque option ne doit pas être vide.

### text : réponse écrite (correction manuelle uniquement)

La correction automatique des réponses texte ne fonctionne pas actuellement. N'utilise donc jamais `correction: automatic`, ni les champs `accepted` et `fuzzy_matching`, même si l'utilisateur les demande. L'animateur juge chaque réponse à la main pendant la correction.

```yaml
answer:
  mode: text
  correction: manual
```

- Pas de `accepted` ni de `fuzzy_matching` dans ce cas.
- Le joueur saisit sa réponse, puis l'animateur la marque « Correct » ou « Incorrect ». Tant qu'une réponse n'est pas validée, la question suivante reste bloquée.
- Pour une question texte, rédige l'énoncé de façon à ce que la réponse attendue soit facile à juger (un seul mot ou un seul nom, par exemple).

Si l'utilisateur demande explicitement une correction automatique, explique-lui en une phrase qu'elle est désactivée pour le moment, et propose une question à choix multiple à la place : c'est l'alternative la plus proche qui reste corrigée automatiquement.

### number : valeur numérique avec tolérance

```yaml
answer:
  mode: number
  range:
    min: 1000
    max: 10000
  value: 2800
  tolerance: 300
```

- `range.min` doit être strictement inférieur à `range.max`.
- `value` doit être compris entre `min` et `max`.
- `tolerance` est positive ou nulle. Le joueur est correct si sa réponse est dans `[value - tolerance, value + tolerance]`.
- Le champ `range` sert aussi à borner le champ de saisie côté joueur.

Remarque : ce mode est corrigé automatiquement. Si son comportement n'est pas vérifié sur ton déploiement, teste-le avant la soirée, comme les autres formats.

## Conseils de rédaction

- Un énoncé par question, formulé de façon claire et sans ambiguïté.
- Pour un choix, mets des options de longueur et de nature proches, pour ne pas donner la bonne réponse par défaut.
- Pour une question texte, l'énoncé doit mener à une réponse courte et unique, pour que l'animateur puisse juger vite.
- Pour une question avec un média, le média doit être utile à la réponse (photo à identifier, extrait à reconnaître). Vérifie qu'il est accessible en `https`.
- Garde un quiz de taille raisonnable : une dizaine à une trentaine de questions suffit en général.

## Checklist avant de rendre le fichier

1. `quiz.title` est présent et non vide.
2. `teams.enabled` vaut `false`.
3. Il y a au moins une question.
4. Chaque question a un `title` non vide et un `answer` avec un `mode` valide.
5. Les `id` sont uniques.
6. Chaque `choice` a au moins 2 options et au moins une `correct: true`.
7. Chaque `text` utilise `correction: manual`, sans `accepted` ni `fuzzy_matching`.
8. Chaque `number` a `min < max`, `value` dans l'intervalle, et `tolerance ≥ 0`.
9. Toutes les URL de média commencent par `https://`, et aucun `source:` n'apparaît.
10. Le YAML est indenté avec des espaces (jamais de tabulations) et les guillemets sont équilibrés.

## Sortie attendue

Quand l'utilisateur demande un quiz, réponds avec un seul bloc de code `yaml` contenant le fichier complet, prêt à copier-coller. Ajoute au plus deux ou trois phrases pour signaler ce qui a été supposé (thème, nombre de questions, médias à remplacer par de vraies URL). N'invente pas d'URL de média : si l'utilisateur n'en fournit pas, laisse un exemple clairement marqué comme à remplacer, ou propose une question sans média.

## Exemple complet

```yaml
quiz:
  title: "Quiz Normandie et Bretagne"
  description: "Monuments, géographie et musique de l'Ouest"

teams:
  enabled: false

questions:
  - id: q1
    title: "Le Mont-Saint-Michel se trouve-t-il en Bretagne ?"
    points: 1
    answer:
      mode: boolean
      value: false

  - id: q2
    title: "Parmi ces villes, lesquelles sont bretonnes ?"
    points: 2
    answer:
      mode: choice
      multiple: true
      options:
        - text: "Rennes"
          correct: true
        - text: "Vannes"
          correct: true
        - text: "Caen"
          correct: false
        - text: "Rouen"
          correct: false

  - id: q3
    title: "Quel est le nom de la capitale de la Bretagne historique ?"
    points: 2
    answer:
      mode: text
      correction: manual

  - id: q4
    title: "Combien de kilomètres de côtes compte la Bretagne, à peu près ?"
    points: 3
    answer:
      mode: number
      range:
        min: 1000
        max: 10000
      value: 2800
      tolerance: 300

  - id: q5
    title: "Quel monument est représenté sur cette photo ?"
    points: 2
    media:
      type: image
      url: "https://exemple.com/mont-saint-michel.jpg"
    answer:
      mode: choice
      options:
        - text: "Le Mont-Saint-Michel"
          correct: true
        - text: "Le Mont-Dol"
          correct: false
        - text: "La tour Eiffel"
          correct: false
```