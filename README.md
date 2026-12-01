# Quizz

Application web de quiz en temps réel. Un animateur crée une salle à partir d'un quiz écrit en YAML, les joueurs la rejoignent, et la partie se déroule question par question avec scores et classement final. Un tchat est disponible dans chaque salle.

## 1. Introduction

### Objectif

Permettre à un animateur de faire jouer un groupe de personnes à un quiz en direct, depuis leurs propres appareils, sans installation. Le quiz est décrit dans un fichier YAML validé côté serveur.

### Fonctionnalités présentes dans le code

- Inscription et connexion par pseudo ou email, session par jeton signé (`auth.service.ts`).
- Liste des salles en attente, mise à jour par long polling (`HomeView.vue`, `room.service.ts`).
- Création d'une salle avec un quiz YAML validé à la création (`CreateRoomSchema`, `RoomService.create`).
- Jointure d'une salle en attente, avec verrou transactionnel sur la salle et l'utilisateur.
- Partie en temps réel : questions, réponses, verrouillage, correction, question suivante, classement final.
- Types de réponse : `boolean`, `choice` (simple ou multiple), `text` (correction automatique avec tolérance aux fautes ou manuelle), `number` (avec tolérance).
- Médias attachables à une question : image, audio, vidéo YouTube (URL `https://` uniquement).
- Tchat par salle, historique et diffusion via Socket.IO.
- Départ d'un joueur, fermeture de la salle par l'animateur, délai de grâce à la déconnexion de l'animateur ou des joueurs.

## 2. Architecture et technologies

### Organisation du dépôt

```
.
├── apps/
│   ├── api/        Backend NestJS (REST + Socket.IO), Prisma, moteur de quiz
│   └── web/        Frontend Vue 3 (Vite, vue-router), servi par nginx en production
├── packages/
│   └── shared/     Schémas Zod et types partagés entre API et web (@quizz/shared)
├── scripts/        Scénarios de test manuels en Node (socket.io-client)
├── docker-compose.yml
└── package.json    Workspaces npm : packages/*, apps/*
```

### Composants et technologies

| Partie | Technologie | Rôle concret dans le code |
|---|---|---|
| API HTTP | NestJS 11, Express | Contrôleurs `auth`, `rooms`, `health` (`app.module.ts`) |
| Temps réel | `@nestjs/websockets`, Socket.IO 4 | `RoomGateway` gère `room:join`, `room:answer`, `room:chat-send`, etc. |
| Base de données | PostgreSQL 16 via Prisma 6 | Modèles `User`, `Room`, `RoomParticipant`, `ChatMessage` (`schema.prisma`) |
| Validation | Zod (`@quizz/shared`) | Schémas HTTP via `ZodValidationPipe`, WebSocket via `safeParse` |
| Quiz YAML | `js-yaml` + Zod | Pipeline `parseQuizString` : YAML → validation → `Quiz` normalisé |
| Moteur de jeu | Classe `GameEngine` en mémoire | Machine à états `lobby → question_active → question_locked → correction → finished` |
| Frontend | Vue 3, vue-router, socket.io-client | Vues `LoginView`, `RegisterView`, `HomeView`, `RoomView` |
| Mise en production | Docker, nginx | `web` sert le build statique et proxy `/api/` et `/socket.io/` vers `api:3000` |

### Principaux échanges

**Requête HTTP (création de salle)** : `HomeView.vue` → `createRoom()` (`services/room.ts`) envoie `POST /api/rooms` avec `Authorization: Bearer <token>`. nginx transmet à `api:3000`. `RoomController.create` applique `ZodValidationPipe(CreateRoomSchema)`, puis `RoomService.create` appelle `parseQuizString` ; en cas d'erreur, la réponse 400 contient `issues`, affichées dans la modale. Sinon, la salle est insérée via Prisma dans PostgreSQL.

**Temps réel (question)** : l'animateur émet `room:lock` (ou `room:correct`, `room:next`…) sur Socket.IO. `RoomGateway.runAsOwner` vérifie l'appartenance à la salle et `ownerId`, applique l'action sur le `GameEngine` en mémoire (`GameService`), puis `broadcastSnapshot` émet `game:snapshot` à `room:<id>`.

### Authentification

`AuthService` génère un jeton HS256 maison : `header.payload.signature`, signature HMAC-SHA256 en hexadécimal, durée 24 h. Le secret vient de `JWT_SECRET` ; le module refuse de démarrer s'il est absent. Les mots de passe sont hachés par `scrypt` avec sel aléatoire. Le jeton est stocké dans `localStorage` (`services/auth.ts`).

## 3. Installation et lancement

### Prérequis

- Docker et Docker Compose (chemin documenté par le dépôt).
- Pour un lancement hors Docker : Node.js 22 (les Dockerfiles utilisent `node:22-alpine`), npm (workspaces), PostgreSQL 16. La version minimale exacte n'est pas précisée dans le dépôt.

### Variables d'environnement

Fichier `.env` à la racine (à partir de `.env.example`) :

```bash
POSTGRES_USER=<user>
POSTGRES_PASSWORD=<password>
POSTGRES_DB=quizz
DATABASE_URL=postgresql://<user>:<password>@db:5432/quizz?schema=public
JWT_SECRET=<une_valeur_secrete>
```

### Lancement avec Docker

```bash
docker compose up --build
```

- Application : port hôte choisi dans la plage `8080-8090` (service `web`, nginx).
- API directe : port hôte choisi dans la plage `3000-3010`.

Docker Compose choisit un port disponible dans la plage configurée pour chaque service. Pour connaître les adresses attribuées après le démarrage :

```bash
docker compose port web 80
docker compose port api 3000
docker compose port db 5432
```

Les scripts de scénario récupèrent automatiquement le port du service `web`. Pour viser une autre instance, définir `BASE_URL` (par exemple `http://localhost:8085`).

Au démarrage du conteneur `api`, la commande exécute `prisma db push --accept-data-loss` puis `node apps/api/dist/main.js`.

#### Générer un quiz YAML valide

L'application ne contient pas de quiz par défaut. Tu peux générer un fichier `quiz.yml` valide avec le skill `quiz-yml` (voir `skills/quizz-yml/SKILLS.md`) ou créer un quiz à partir de zéro en respectant le schéma décrit dans ce fichier.

### Base de données

Aucun fichier de seed n'est présent dans le dépôt. Les comptes sont créés via l'inscription. Les migrations Prisma ne sont pas versionnées : le schéma est appliqué avec `db push`.

## 4. Bugs connus

Certains bugs sont connus mais non corrigés par faute de temps. Ils sont listés ici pour information.

1. **Message d'erreur en anglais/français mélangé** : `room.gateway.ts` renvoie des messages techniques anglais (`error.message` de `GameEngineError` est en français mais certains `WsException` sont en français ; `Error` bruts de Socket.IO peuvent être en anglais).

2. **Fermeture de l'onglet** : le joueur reste dans la salle côté serveur dans le cas où le joueur souhaite revenir. Cela peut provoquer le blocage si le meme utilisateur souhaite rejoindre une autre salle ensuite.

3. **Quitter la salle à la fin de partie** : Le joueur ne peut pas quitter la salle à la fin de partie, il doit attendre que l'animateur ferme la salle.

## 5. Gestion du temps réel

### 5.1 Long polling (liste des salles)

**Où** : `apps/web/src/view/HomeView.vue` (`startRoomPolling`), `apps/web/src/services/room.ts` (`pollRooms`), `apps/api/src/room.controller.ts` (`GET rooms/poll`), `apps/api/src/room.service.ts` (`poll`, `notifyChanged`).

**Déroulement** :

1. Au montage de `HomeView`, `fetchData()` récupère la liste initiale (`GET /api/rooms`), puis `startRoomPolling()` démarre une boucle.
2. Le client envoie `GET /api/rooms/poll?version=<n>` avec un `AbortController`.
3. Côté serveur, `RoomService.poll(version)` compare `version` à `roomVersion`. Si différente, la réponse est immédiate. Sinon, la requête reste en attente : un `Promise` est ajoutée à `pendingPolls` avec un timeout de 30 s.
4. Toute modification de salle (`create`, `join`, `leave`, `markInProgress`, `markFinished`, `deleteRoom`, etc.) appelle `notifyChanged()`, qui incrémente `roomVersion` et résout les requêtes en attente avec `changed = true`.
5. La réponse contient `{ rooms, version, changed }`. Le client met à jour `rooms` et `roomsVersion`, puis relance la requête.
6. En cas d'erreur, le client attend 1 s avant de réessayer ; l'abandon se fait via `active = false` au démontage.

**Pourquoi** : la liste des salles doit se mettre à jour sans socket dédié, et ce flux est indépendant du chat et de la partie. Le long polling réutilise HTTP et le même `Authorization`, sans ajouter de connexion persistante.

**Avantages** : simple, compatible avec nginx sans configuration spéciale (le bloc `/api/` a `proxy_buffering off` et `proxy_read_timeout 1h`), pas de logique de reconnexion supplémentaire.

**Limites** : une requête HTTP par onglet ouvert en permanence ; chaque réponse renvoie toute la liste ; la version est en mémoire, donc non partagée entre instances ; le polling ne concerne que la liste publique (`state = WAITING`), pas le déroulement de partie.

### 5.2 Socket.IO (salle et partie)

**Initialisation serveur** : `RoomGateway` est un `@WebSocketGateway({ cors: { origin: true } })` déclaré dans `app.module.ts`. Il est servi sur le même port que l'API HTTP (3000). Aucun namespace n'est défini : tout passe par le namespace par défaut `/`.

**Connexion client** : `RoomView.vue` appelle `io({ auth: { token: session.token } })`. Le gateway lit `client.handshake.auth.token` (ou l'en-tête `authorization`) dans `getAuthenticatedUserId`. Un jeton invalide provoque une erreur `connect_error` ; le client redirige alors vers `/login` via `handleUnauthorized`.

**Rooms Socket.IO** : après `room:join`, le socket rejoint `room:<roomId>` (`client.join`). Toutes les diffusions passent par `this.server.to('room:<id>').emit(...)`. Le gateway maintient en plus `socketRooms: Map<socketId, {roomId, userId}>` pour retrouver l'appartenance sans relire la base.

**Événements client → serveur** (`@SubscribeMessage`) :

| Événement | Rôle |
|---|---|
| `room:join` | Rejoint la salle, renvoie l'historique du chat et le snapshot de partie si elle existe |
| `room:leave` | Quitte la salle côté socket et base |
| `room:chat-send` | Envoie un message (validé par `SendChatMessageSchema`) |
| `room:chat-history` | Redemande l'historique |
| `room:start` | Animateur : crée le `GameEngine` à partir de `quizYaml` et passe la salle `IN_PROGRESS` |
| `room:answer` | Joueur : soumet une réponse |
| `room:lock`, `room:correct`, `room:next`, `room:validate` | Animateur : pilotage de la question |
| `room:quit`, `room:close` | Départ d'un joueur, fermeture de salle par l'animateur |

**Événements serveur → client** :

| Événement | Rôle |
|---|---|
| `game:snapshot` | État de partie, diffusé à toute la salle après chaque action ; masqué selon le rôle et l'état |
| `game:host-status` | Présence de l'animateur (`connected: true/false`) |
| `game:ended` | Classement final envoyé aux joueurs (pas à l'animateur) |
| `room:chat-message`, `room:chat-history` | Tchat |
| `room:participant-updated`, `room:deleted`, `room:closed` | Changements de salle |

**Snapshot filtré** : `getSnapshot()` renvoie la question avec `maskQuestion` tant que l'état n'est ni `correction` ni `finished`. `currentQuestionAnswers` n'est rempli qu'en correction.

**Délais de grâce** : `GameService` gère deux minuteries (`startHostGrace` 45 s, `startPlayersGrace` 30 s). À expiration, la partie est clôturée (`closeOnExpiry`) puis marquée `FINISHED`.

**Pourquoi Socket.IO** : diffusion bidirectionnelle avec rooms natives, reconnexion automatique côté client, callbacks d'acquittement (`emit(event, payload, callback)`) utilisés pour toutes les actions de jeu.

**Avantages** : latence faible, gestion des salles intégrée, callbacks utiles pour afficher les erreurs.

**Limites** : état de connexion en mémoire (instance unique), nginx doit être configuré pour `Upgrade` (c'est le cas dans `apps/web/nginx.conf`), et la sécurité dépend de la vérification faite à chaque événement (`assertOwner`, appartenance à `socketRooms`).