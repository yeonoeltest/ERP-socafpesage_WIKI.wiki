<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Gestion des sessions — Kouyatra ERP (front Angular)</h1>
<blockquote>
<p>Comment l'application web s'authentifie auprès de <code>kyerp-api</code>, de l'inscription jusqu'à la création de l'entreprise, et pourquoi on utilise une <strong>session serveur</strong> plutôt qu'un <strong>JWT</strong>.</p>
</blockquote>
<p><strong>Sommaire</strong></p>
<ul>
<li><a href="https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#1-principe-en-une-minute">1. Principe en une minute</a></li>
<li><a href="https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#2-vocabulaire">2. Vocabulaire</a></li>
<li><a href="https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#3-vue-densemble-du-parcours">3. Vue d'ensemble du parcours</a></li>
<li><a href="https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#4-le-parcours-%C3%A9tape-par-%C3%A9tape">4. Le parcours étape par étape</a></li>
<li><a href="https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#5-situations-hors-parcours">5. Situations hors parcours</a></li>
<li><a href="https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#6-o%C3%B9-vit-chaque-information">6. Où vit chaque information</a></li>
<li><a href="https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#7-dur%C3%A9e-de-la-session">7. Durée de la session</a></li>
<li><a href="https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#8-architecture-c%C3%B4t%C3%A9-front">8. Architecture côté front</a></li>
<li><a href="https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#9-jwt-ou-session--lequel-choisir-">9. JWT ou session : lequel choisir ?</a></li>
<li><a href="https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#10-r%C3%A8gles-%C3%A0-respecter">10. Règles à respecter</a></li>
</ul>
<hr>
<h2>1. Principe en une minute</h2>

  | Modèle « jeton » (JWT) | Modèle Kouyatra (session serveur)
-- | -- | --
Qui garde la preuve d'identité ? | Le front (souvent dans le localStorage) | Le navigateur (cookie HttpOnly)
Qui l'envoie ? | Le code Angular (Authorization: Bearer …) | Le navigateur, automatiquement
Où est l'état de la session ? | Dans le jeton lui-même | Sur le serveur (base de données)
Ce que le front garde | Le jeton | Un petit secret en mémoire : le jeton CSRF


<h3>Idées reçues</h3>
<ol>
<li><strong>« Le JWT est sans état, donc plus scalable. »</strong> Dès qu'on veut une vraie déconnexion ou bloquer un compte immédiatement, il faut une liste de jetons révoqués : on recrée un état, avec plus de complexité. Une session se met très bien à l'échelle avec un stockage partagé (Redis, base de données).</li>
<li><strong>« Le JWT est plus sécurisé car signé. »</strong> La signature empêche de <strong>modifier</strong> le jeton, pas de le <strong>voler</strong>. Un JWT volé reste utilisable jusqu'à son expiration.</li>
<li><strong>« Un JWT dans un cookie <code>HttpOnly</code>, c'est pareil qu'une session. »</strong> On gagne la protection contre le vol, mais on hérite du besoin de CSRF, et le problème de révocation reste.</li>
</ol>
<h3>Le modèle hybride</h3>
<p>Jeton d'accès <strong>très court</strong> (5 à 15 min) en mémoire + jeton de renouvellement en cookie <code>HttpOnly</code>, révocable côté serveur. Utile quand une même API sert un site web, une application mobile et des partenaires. Plus complexe à bien faire, inutile quand le front et l'API vont ensemble.</p>
<h3>Pourquoi Kouyatra utilise la session</h3>
<ul>
<li>Front et API sur <strong>le même domaine</strong> (proxy <code>/api</code>) : terrain idéal des cookies.</li>
<li>ERP manipulant <strong>ventes, stocks et trésorerie</strong>, souvent sur des <strong>postes partagés</strong> : la protection contre le vol et la <strong>révocation immédiate</strong> priment.</li>
<li>Besoin de <strong>phases et de rotation</strong> (session limitée puis opérationnelle) et d'une <strong>expiration par inactivité</strong> : la session serveur le fait simplement.</li>
<li>Application <strong>Flutter</strong> : même mécanisme, avec un gestionnaire de cookies natif.</li>
<li>Le jour où l'API s'ouvrira à des <strong>partenaires externes</strong>, on ajoutera des jetons d'API <strong>pour ces programmes uniquement</strong>.</li>
</ul>
<hr>
<h2>10. Règles à respecter</h2>
<ul>
<li>❌ Ne jamais stocker le jeton CSRF, l'email ou le mot de passe sur le disque (<code>localStorage</code>, <code>sessionStorage</code>, IndexedDB).</li>
<li>❌ Ne jamais journaliser un jeton (lien email, CSRF) ni un corps de requête d'authentification : seulement le <strong>statut HTTP</strong>.</li>
<li>❌ Aucun appel en boucle pour prolonger la session.</li>
<li>❌ Aucun en-tête <code>Authorization: Bearer</code> vers <code>kyerp-api</code>.</li>
<li>✅ <code>X-CSRF-Token</code> sur toute écriture (<code>POST</code>, <code>PATCH</code>, <code>PUT</code>, <code>DELETE</code>) qui le demande.</li>
<li>✅ <code>If-Match</code> avec l'ETag exact sur les écritures versionnées ; en cas de <code>412</code>, relire et proposer de réappliquer, sans écraser.</li>
<li>✅ Une <code>Idempotency-Key</code> par action, <strong>réutilisée</strong> pour réessayer la même action après une erreur incertaine (<code>503</code>, réseau).</li>
<li>✅ Recette en <strong>HTTPS</strong> (<code>https://localhost:4200</code>) : les cookies <code>__Host-</code> l'exigent.</li>
<li>✅ En cas de <code>401</code> sur une page protégée : retour à la connexion.</li>
</ul>
<hr>
<p><em>Références : fiches API-002 à API-009, AUTH-01 à AUTH-04 · contrat <code>kyerp-contracts/openapi/kyerp-iam.v1.yaml</code>.</em></p></body></html><!--EndFragment-->
</body>
</html># Gestion des sessions — Kouyatra ERP (front Angular)

> Comment l'application web s'authentifie auprès de `kyerp-api`, de l'inscription jusqu'à la création de l'entreprise, et pourquoi on utilise une **session serveur** plutôt qu'un **JWT**.

**Sommaire**

- [[1. Principe en une minute](https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#1-principe-en-une-minute)](#1-principe-en-une-minute)
- [[2. Vocabulaire](https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#2-vocabulaire)](#2-vocabulaire)
- [[3. Vue d'ensemble du parcours](https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#3-vue-densemble-du-parcours)](#3-vue-densemble-du-parcours)
- [[4. Le parcours étape par étape](https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#4-le-parcours-%C3%A9tape-par-%C3%A9tape)](#4-le-parcours-étape-par-étape)
- [[5. Situations hors parcours](https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#5-situations-hors-parcours)](#5-situations-hors-parcours)
- [[6. Où vit chaque information](https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#6-o%C3%B9-vit-chaque-information)](#6-où-vit-chaque-information)
- [[7. Durée de la session](https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#7-dur%C3%A9e-de-la-session)](#7-durée-de-la-session)
- [[8. Architecture côté front](https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#8-architecture-c%C3%B4t%C3%A9-front)](#8-architecture-côté-front)
- [[9. JWT ou session : lequel choisir ?](https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#9-jwt-ou-session--lequel-choisir-)](#9-jwt-ou-session--lequel-choisir-)
- [[10. Règles à respecter](https://claude.ai/chat/240323f6-3e6b-4a1e-97ee-58e0ab23f2f5#10-r%C3%A8gles-%C3%A0-respecter)](#10-règles-à-respecter)

---

## 1. Principe en une minute

| | Modèle « jeton » (JWT) | Modèle Kouyatra (session serveur) |
| --- | --- | --- |
| Qui garde la preuve d'identité ? | Le **front** (souvent dans le `localStorage`) | Le **navigateur** (cookie `HttpOnly`) |
| Qui l'envoie ? | Le code Angular (`Authorization: Bearer …`) | Le navigateur, **automatiquement** |
| Où est l'état de la session ? | Dans le jeton lui-même | Sur le **serveur** (base de données) |
| Ce que le front garde | Le jeton | Un petit secret en mémoire : le **jeton CSRF** |

En une phrase : **avec un JWT, c'est le front qui porte l'identité ; avec une session, c'est le navigateur qui la porte et le serveur qui la garde.** Le front ne tient qu'un jeton CSRF en mémoire, pour prouver que les actions viennent bien de sa page.

---

## 2. Vocabulaire

| Terme | Définition |
| --- | --- |
| **Cookie de session** (`__Host-kyerp_session`) | Identifiant opaque de la session, posé par le serveur. `HttpOnly` : illisible par le JavaScript. |
| **Cookie d'intention** (`__Host-kyerp_onboarding_intent`) | Relie le navigateur à une demande d'inscription en cours. |
| **Préfixe `__Host-`** | Impose un cookie HTTPS uniquement, limité au domaine exact, impossible à modifier depuis un sous-domaine. |
| **Jeton CSRF** (`csrf_token`) | Secret renvoyé dans le corps des réponses, gardé **en mémoire**, envoyé dans l'en-tête `X-CSRF-Token` pour chaque écriture. |
| **CSRF** | *Cross-Site Request Forgery* : un site malveillant fait envoyer une requête par le navigateur de la victime, cookie compris. Le jeton CSRF bloque cette attaque. |
| **ETag / `If-Match`** | Version d'une ressource. Envoyée à l'écriture pour ne pas écraser une modification faite ailleurs (sinon `412`). |
| **`Idempotency-Key`** | Clé unique par action : renvoyer la même requête (double clic, réseau coupé) ne crée pas de doublon. |
| **Phase** | Niveau de la session : `ONBOARDING_VERIFIED` (limitée à l'inscription) ou `OPERATIONAL` (accès complet). |
| **Rotation** | Remplacement du cookie de session quand les droits augmentent : l'ancien est révoqué. |

---

## 3. Vue d'ensemble du parcours

```mermaid
sequenceDiagram
    autonumber
    actor U as Utilisateur
    participant B as Navigateur (cookies)
    participant F as Front Angular (mémoire)
    participant A as kyerp-api

    U->>F: Remplit le formulaire Compte
    F->>A: POST /iam/registration-requests
    A-->>B: 202 + Set-Cookie intent
    Note over A: Compte provisoire + email (outbox)

    U->>F: Ouvre le lien reçu par email
    Note over F: Jeton du lien lu puis retiré de l'URL
    U->>F: Clic « Confirmer mon adresse »
    F->>A: POST /iam/email-verification-requests/confirmations
    A-->>B: 200 + Set-Cookie session (ONBOARDING_VERIFIED)
    A-->>F: csrf_token
    Note over F: CSRF gardé en mémoire

    F->>A: GET /iam/registrations/current
    F->>A: GET /iam/registrations/{id}
    A-->>F: Brouillon + ETag

    U->>F: « Créer mon espace Kouyatra »
    F->>A: PATCH /iam/registrations/{id}/draft (If-Match, CSRF)
    A-->>F: 200 + nouvel ETag
    F->>A: POST /iam/registrations/{id}/finalization (If-Match, CSRF)
    A-->>F: 201 Company + Society créées
    F->>A: POST /iam/sessions/promotions (CSRF)
    A-->>B: 200 + nouveau cookie (OPERATIONAL)
    A-->>F: nouveau csrf_token
    F->>A: GET /iam/sessions/current
    A-->>F: user + session
    F-->>U: Écran « Vos sociétés »
```

Toutes les adresses commencent par `/api/v1`. Le cookie de session est joint **automatiquement** par le navigateur à chaque appel après sa création.

---

## 4. Le parcours étape par étape

Légende : **→** envoyé par le front · **←** renvoyé par le backend · 🍪 géré par le navigateur · 🧠 gardé en mémoire par le front.

### Étape 1 — Demande d'inscription (API-002)

```http
POST /api/v1/iam/registration-requests
Content-Type: application/json
Idempotency-Key: <uuid>

{
  "definition_code": "founder-registration",
  "version_id": "<uuid>",
  "answers": {
    "account": { "display_name": "Awa Koné", "email": "awa@example.com", "password": "…" }
  }
}
```

- **←** `202` **neutre** : même réponse, que l'adresse existe ou non (on ne révèle aucun compte).
- 🍪 `Set-Cookie: __Host-kyerp_onboarding_intent`
- Côté serveur : compte provisoire créé, email placé dans l'outbox.
- 🧠 Nom et email gardés pour l'écran d'attente. **Le mot de passe n'est conservé nulle part.**
- Ni session ni CSRF : l'utilisateur est anonyme.

### Étape 2 — Ouverture du lien de l'email

- Aucun appel API à l'ouverture (un scanner de liens ne doit rien consommer).
- Un script dans `index.html` lit le jeton, **le retire de l'URL**, et le garde 🧠 en mémoire.
- L'écran affiche le bouton « Confirmer mon adresse ».

### Étape 3 — Confirmation de l'adresse (API-003) — *la session naît ici*

```http
POST /api/v1/iam/email-verification-requests/confirmations
Content-Type: application/json
Idempotency-Key: <uuid>

{ "token": "<jeton du lien>" }
```

🍪 Le navigateur joint le cookie d'intention.

| Cas | Réponse | Résultat |
| --- | --- | --- |
| Même navigateur que l'inscription | `200` `next_action: CONTINUE_ONBOARDING` + `session { phase: ONBOARDING_VERIFIED, csrf_token }` + 🍪 cookie de session | Session **limitée** à l'inscription |
| Autre navigateur | `200` `next_action: SIGN_IN`, sans session | Adresse vérifiée, connexion nécessaire |

🧠 Le `csrf_token` est rangé dans le `SessionStore`.

### Étape 4 — Retrouver le dossier (API-006, API-007)

```http
GET /api/v1/iam/registrations/current
```

**←** `200` `{ registration_id, version_id, revision, expires_at }` — ou `204` : aucun dossier.

```http
GET /api/v1/iam/registrations/{registration_id}
```

**←** `200` `{ draft.answers.company, revision, expires_at }` + en-tête **`ETag`**

🧠 Identifiant du dossier et ETag. Lectures : pas de CSRF.

### Étape 5 — Enregistrer l'entreprise (API-008)

```http
PATCH /api/v1/iam/registrations/{registration_id}/draft
Content-Type: application/json
If-Match: <ETag>
X-CSRF-Token: <csrf_token>

{ "answers": { "company": { "name": "Kouyaté Distribution", "city": "Abidjan", "country_code": "CI", "default_currency_code": "XOF" } } }
```

- **←** `200` + **nouvel ETag** (🧠 remplace l'ancien).
- `412` : le dossier a changé ailleurs (autre onglet) → relecture, aucune donnée écrasée.
- Première **écriture** : CSRF (preuve d'origine) + ETag (preuve de version).

### Étape 6 — Créer l'espace (API-009)

```http
POST /api/v1/iam/registrations/{registration_id}/finalization
Content-Type: application/json
If-Match: <ETag>
X-CSRF-Token: <csrf_token>
Idempotency-Key: <uuid>

{}
```

- **←** `201` (créé) ou `200` (déjà créé : double clic, réponse perdue).
- Côté serveur : Company, Society principale et affiliation créées.
- ⚠️ **La session reste `ONBOARDING_VERIFIED`** : l'espace existe, l'utilisateur n'y a pas encore accès.

### Étape 7 — Activer la session (AUTH-04)

```http
POST /api/v1/iam/sessions/promotions
Content-Type: application/json
X-CSRF-Token: <csrf_token>
Idempotency-Key: <uuid>

{ "registration_id": "<registration_id>" }
```

- **←** `200` `{ next_action: SELECT_SOCIETY, session { phase: OPERATIONAL, csrf_token } }`
- 🍪 **Nouveau cookie** : l'ancien est révoqué (rotation).
- 🧠 Le jeton CSRF est **remplacé** par le nouveau.

### Étape 8 — Lire l'identité (AUTH-02)

```http
GET /api/v1/iam/sessions/current
```

- **←** `200` `{ user { display_name, email }, session { phase, csrf_token, expires_at } }`
- 🧠 Nom et email connus, même si le lien a été ouvert dans un autre onglet.
- Ouverture de l'écran « Vos sociétés ».

---

## 5. Situations hors parcours

| Situation | Requête | Réponse |
| --- | --- | --- |
| **Connexion** (AUTH-01) | `POST /api/v1/iam/sessions` — `{ email, password }` | `200` user + session + 🍪 nouveau cookie. Orientation : `OPERATIONAL` → sociétés, `ONBOARDING_VERIFIED` → étape Entreprise |
| **Identifiants faux** | idem | `401` — **même message** que le compte existe ou non |
| **Rechargement de page** (AUTH-02) | `GET /api/v1/iam/sessions/current` au démarrage | `200` : la mémoire est reconstruite · `401` : écran de connexion |
| **Déconnexion** (AUTH-03) | `DELETE /api/v1/iam/sessions/current` + `X-CSRF-Token` | `204` : session supprimée, cookie effacé |
| **CSRF refusé à la déconnexion** | idem | `403` → relecture du CSRF par AUTH-02, puis **un seul** nouvel essai |
| **Session expirée** | aucune | Le prochain appel reçoit `401` → retour à la connexion, message « session expirée » |

---

## 6. Où vit chaque information

| Information | Endroit | Durée |
| --- | --- | --- |
| Cookie d'intention, cookie de session | 🍪 Navigateur (`HttpOnly`) | Fixée par le serveur |
| Jeton CSRF, nom, email | 🧠 Mémoire (signals du `SessionStore`) | Jusqu'au rechargement, puis AUTH-02 |
| Identifiant du dossier, ETag | 🧠 Mémoire (`RegistrationStore`) | Le temps de l'étape |
| Clés d'idempotence, jeton du lien | 🧠 Mémoire | Le temps de l'action |
| État réel de la session | Serveur (base de données) | 30 min d'inactivité, 12 h max |
| Mot de passe | **Nulle part** | Envoyé une fois, jamais gardé |
| `localStorage` / disque | **Rien** | — |

> **Pourquoi jamais le `localStorage` ?** Tout script de la page peut le lire. Une faille XSS suffirait à voler le jeton CSRF (et la protection tomberait) ou les données personnelles. Il survit aussi à la fermeture du navigateur, ce qui est dangereux sur un poste partagé.

---

## 7. Durée de la session

| Limite | Valeur actuelle | Fonctionnement |
| --- | --- | --- |
| Inactivité | **30 minutes** | Le compteur repart à chaque requête réelle de l'utilisateur |
| Durée maximale | **12 heures** | Compte depuis la connexion, même en activité continue |

- La première échéance atteinte l'emporte ; le serveur l'indique dans `session.expires_at`.
- Valeurs **configurables** côté backend.
- Le front **ne fait aucun appel en boucle** pour garder la session ouverte : seule l'activité réelle la prolonge.
- « Maintenir ma session active » : **non disponible**, le contrat d'AUTH-01 ne le prévoit pas. Option préparée côté front, masquée (`AUTH_FEATURES.rememberMe = false`), en attente d'une décision produit et backend.

---

## 8. Architecture côté front

Tout ce qui concerne la session vit dans `src/app/core/auth/`, car elle sert à toute l'application.

| Élément | Rôle |
| --- | --- |
| `SessionStore` | État en mémoire : phase, jeton CSRF, utilisateur. Aucun appel HTTP. |
| `SessionApiService` | Appels HTTP AUTH-01 à AUTH-04, conversion des réponses (snake_case → camelCase). Aucun état. |
| `SessionService` | Logique : `restore()` (AUTH-02), `signIn()` (AUTH-01), `signOut()` (AUTH-03 avec relecture du CSRF). |
| `LogoutService` | Point d'entrée unique de la déconnexion pour les écrans. |
| `operationalSessionGuard` | N'ouvre « Vos sociétés » et l'espace de travail qu'en phase `OPERATIONAL`. |
| `sessionExpiredInterceptor` | Au premier `401` inattendu : vide la mémoire, renvoie vers `/login?reason=expired`. |
| Initialiseur (`app.config.ts`) | Appelle AUTH-02 **une fois** au démarrage, avant la première navigation. |

Côté inscription (`features/onboarding/`) :

| Élément | Rôle |
| --- | --- |
| `RegistrationService` | Appels API-006 à API-009. |
| `RegistrationStore` | Identifiant du dossier, ETag, enchaînement « sauvegarder → créer → activer » en un clic, clés d'idempotence. |

Le **cookie n'apparaît nulle part dans le code** : c'est le navigateur qui s'en occupe. Le **proxy** `/api` (développement) ou Nginx (production) garde le front et l'API sur le même domaine, pour que le navigateur accepte et renvoie le cookie sans configuration CORS.

---

## 9. JWT ou session : lequel choisir ?

### La règle

> **Application web dans un navigateur, avec son propre backend → session serveur + cookie `HttpOnly` + CSRF.**
>
> **API appelée par d'autres programmes (services, partenaires, intégrations) → jeton.**

C'est aussi la recommandation de l'OWASP pour les applications navigateur.

### Comparaison

| Critère | Session serveur | JWT |
| --- | --- | --- |
| Vol par faille XSS | ✅ Protégé (`HttpOnly`) | ❌ Exposé s'il est dans le `localStorage` |
| Falsification (CSRF) | ⚠️ À protéger (jeton CSRF, `SameSite`, contrôle d'origine) | ✅ Peu exposé (pas d'envoi automatique) |
| Déconnexion / révocation | ✅ Immédiate | ❌ Valable jusqu'à expiration, sauf liste noire |
| Expiration par inactivité | ✅ Naturelle | ❌ Complexe |
| Changement de droits | ✅ Rotation du cookie | ⚠️ Nouveau jeton, l'ancien reste valable |
| Charge serveur | ⚠️ Lecture de session à chaque requête | ✅ Vérification de signature seule |
| Plusieurs domaines / services | ⚠️ Plus délicat | ✅ Naturel |
| Clients non navigateurs | ⚠️ Peu adapté | ✅ Fait pour ça |

### Idées reçues

1. **« Le JWT est sans état, donc plus scalable. »** Dès qu'on veut une vraie déconnexion ou bloquer un compte immédiatement, il faut une liste de jetons révoqués : on recrée un état, avec plus de complexité. Une session se met très bien à l'échelle avec un stockage partagé (Redis, base de données).
2. **« Le JWT est plus sécurisé car signé. »** La signature empêche de **modifier** le jeton, pas de le **voler**. Un JWT volé reste utilisable jusqu'à son expiration.
3. **« Un JWT dans un cookie `HttpOnly`, c'est pareil qu'une session. »** On gagne la protection contre le vol, mais on hérite du besoin de CSRF, et le problème de révocation reste.

### Le modèle hybride

Jeton d'accès **très court** (5 à 15 min) en mémoire + jeton de renouvellement en cookie `HttpOnly`, révocable côté serveur. Utile quand une même API sert un site web, une application mobile et des partenaires. Plus complexe à bien faire, inutile quand le front et l'API vont ensemble.

### Pourquoi Kouyatra utilise la session

- Front et API sur **le même domaine** (proxy `/api`) : terrain idéal des cookies.
- ERP manipulant **ventes, stocks et trésorerie**, souvent sur des **postes partagés** : la protection contre le vol et la **révocation immédiate** priment.
- Besoin de **phases et de rotation** (session limitée puis opérationnelle) et d'une **expiration par inactivité** : la session serveur le fait simplement.
- Application **Flutter** : même mécanisme, avec un gestionnaire de cookies natif.
- Le jour où l'API s'ouvrira à des **partenaires externes**, on ajoutera des jetons d'API **pour ces programmes uniquement**.

---

## 10. Règles à respecter

- ❌ Ne jamais stocker le jeton CSRF, l'email ou le mot de passe sur le disque (`localStorage`, `sessionStorage`, IndexedDB).
- ❌ Ne jamais journaliser un jeton (lien email, CSRF) ni un corps de requête d'authentification : seulement le **statut HTTP**.
- ❌ Aucun appel en boucle pour prolonger la session.
- ❌ Aucun en-tête `Authorization: Bearer` vers `kyerp-api`.
- ✅ `X-CSRF-Token` sur toute écriture (`POST`, `PATCH`, `PUT`, `DELETE`) qui le demande.
- ✅ `If-Match` avec l'ETag exact sur les écritures versionnées ; en cas de `412`, relire et proposer de réappliquer, sans écraser.
- ✅ Une `Idempotency-Key` par action, **réutilisée** pour réessayer la même action après une erreur incertaine (`503`, réseau).
- ✅ Recette en **HTTPS** (`https://localhost:4200`) : les cookies `__Host-` l'exigent.
- ✅ En cas de `401` sur une page protégée : retour à la connexion.

---

*Références : fiches API-002 à API-009, AUTH-01 à AUTH-04 · contrat `kyerp-contracts/openapi/kyerp-iam.v1.yaml`.*