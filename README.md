<!-- markdownlint-disable no-emphasis-as-heading -->
# Authentification et gestion de session avec OWASP ZAP

|Temps à disposition|90'|
|---|:---|
|**Objectifs**|A la fin de l'activité, l'apprenti est en mesure de : <br> - Configurer un proxy ZAP et y faire passer le trafic du navigateur.<br> - Identifier les points d'authentification d'une application Web.<br> - Analyser une requête de connexion et évaluer la transmission des identifiants.<br> - Expliquer le risque d'énumération de comptes via les messages d'erreur.<br> - Décoder un jeton de session (JWT) et repérer les données sensibles.<br> - Vérifier les attributs des cookies et les en-têtes de sécurité HTTP.<br> - Tester la résistance d'un formulaire au brute force avec un fuzzer.<br> - Vérifier le contrôle d'accès par rejeu de requêtes.<br> - Distinguer une alerte ZAP confirmée d'un faux positif.<br> - Rédiger une fiche de constats avec preuve, risque et recommandation.|
|**Modalité**|Travail individuel|

## Introduction

Dans cette activité **« Authentification et gestion de session »**, vous allez étudier la partie d'une application Web qui décide qui peut entrer et qui peut rester connecté. Le mécanisme de connexion est souvent la première cible d'un attaquant : un mot de passe trop faible, un jeton de session mal protégé ou un contrôle d'accès oublié suffisent à compromettre des données. Cette activité se concentre donc sur ces points précis, et non sur l'ensemble de l'application.

L'application sur laquelle vous travaillerez est **OWASP Juice Shop**, déjà fournie dans le projet sous forme de **container Docker** prêt à l'emploi. Elle est volontairement vulnérable et sert de support pédagogique. Vous l'utiliserez dans un environnement isolé, uniquement en local.

Pour observer et tester ces mécanismes, vous utiliserez **OWASP ZAP** et plusieurs de ses fonctions :

- Intercepter le trafic d'authentification via le proxy.
- Examiner les requêtes de connexion, les jetons et les cookies dans l'historique.
- Rejouer une requête, avec ou sans ses éléments d'authentification.
- Fuzzer un champ (par exemple le mot de passe) à l'aide d'une liste fournie.
- Lancer un scan actif ciblé et interpréter les alertes liées à la session.

L'objectif est de vous faire passer de l'observation (« que se passe-t-il quand je me connecte ? ») à l'analyse (« qu'est-ce que cela permet à un attaquant ? ») puis à la recommandation (« que corriger, et comment le vérifier ? »). Cette démarche correspond à ce qu'un auditeur fait réellement dans un audit de sécurité.

**Règle essentielle :** les tests réalisés dans cette activité ne doivent viser que l'instance locale de Juice Shop (`http://localhost:3000`). Ne lancez jamais de fuzzing, de brute force ni de scan actif contre un site réel sans autorisation écrite.

## Travail à réaliser

L'objectif général est de cartographier le processus d'authentification de l'application, d'en analyser les échanges et les jetons de session, de tester quelques contrôles simples, puis de rédiger une fiche de constats.

Le travail est découpé en huit étapes, pour une durée indicative totale de 90 minutes.

| Étape | Durée | Contenu |
|---|---|---|
| 1. Préparation | 10 min | Lancement de l'environnement |
| 2. Cartographie du login | 10 min | Repérer les points d'authentification |
| 3. Analyse de la requête de connexion | 15 min | Données envoyées et réponse |
| 4. Analyse du jeton de session | 10 min | Cookie ou jeton, contenu et durée de vie |
| 5. Attributs des cookies et en-têtes | 10 min | HttpOnly, Secure, SameSite, en-têtes de sécurité |
| 6. Fuzzing du mot de passe | 10 min | Résistance au brute force et messages d'erreur |
| 7. Contrôle d'accès par rejeu | 10 min | Accès aux données sans jeton ou avec un autre identifiant |
| 8. Rapport de constats | 15 min | Synthèse et recommandations |

### Étape 1 — Préparation (10 min)

- Vérifiez que Docker est installé et en cours d'exécution.
- Lancez le service `OWASP Juice Shop` avec `docker-compose`, fourni dans le repository. L'application répond par défaut sur le port **3000**.
- Vérifiez dans un navigateur que la page d'accueil s'affiche.
- Lancez **OWASP ZAP**, puis dans *Démarrage rapide → Manuel Explore*, entrez `http://localhost:3000`.
- Dans le navigateur contrôlé par ZAP, ouvrez la page de connexion et vérifiez que les requêtes apparaissent dans l'onglet **History**.

*Question :* quels deux éléments vous permettent de confirmer que ZAP intercepte bien votre trafic ?

### Étape 2 — Cartographie du processus d'authentification (10 min)

Identifiez les points d'entrée liés à l'authentification : connexion, inscription, changement ou réinitialisation de mot de passe, consultation du profil.

*Actions*

- Parcourez les pages *Connexion*, *Inscription* et, si elle existe, la procédure de mot de passe oublié.
- Notez, pour chaque action, l'URL appelée et la méthode HTTP utilisée.

*Questions*

- Listez les URL liées à l'authentification que vous avez repérées.
- Quelles actions sont accessibles sans être connecté ? Lesquelles nécessitent une session ?
- Le formulaire de connexion envoie-t-il une requête classique (form-data) ou une requête JSON ?

### Étape 3 — Analyse de la requête de connexion (15 min)

Sélectionnez la requête de connexion dans l'historique (par exemple `POST /rest/user/login`) et ouvrez les onglets **Request** puis **Response**.

*Actions*

- Relevez le format du corps de la requête et les champs transmis.
- Relevez les en-têtes de la requête et de la réponse.
- Identifiez le contenu renvoyé après une connexion réussie, puis après une connexion échouée.

*Questions*

- Quels champs sont envoyés pour l'authentification ? Le mot de passe apparaît-il en clair dans la requête ?
- La connexion se fait-elle en HTTP ou en HTTPS ? Quel risque existe-t-il si un réseau intermédiaire est compromis ?
- Comparez la réponse en cas de succès et en cas d'échec : que révèle la différence ? Un attaquant peut-il savoir si un compte existe ?
- Le message d'erreur est-il identique pour un mauvais identifiant et pour un mauvais mot de passe ? Quel est l'intérêt de cette précaution ?

### Étape 4 — Analyse du jeton de session (10 min)

Repérez comment l'application maintient la connexion : cookie, en-tête `Authorization`, ou jeton renvoyé dans le corps de la réponse. Dans Juice Shop, le jeton prend en général la forme d'un **JWT** (trois parties séparées par des points).

*Actions*

- Localisez le jeton dans la réponse de connexion, puis dans les requêtes suivantes.
- Découpez le jeton en trois parties : en-tête, contenu (payload), signature. Décodez les deux premières parties en Base64 à l'aide d'un outil local (par exemple une commande `base64 -d` dans un terminal).
- Ne validez pas le jeton sur un site tiers : travaillez en local.

*Questions*

- Quel algorithme de signature est indiqué dans l'en-tête du jeton ?
- Quelles informations figurent dans le payload ? Certaines sont-elles inutiles ou sensibles à montrer à un client ?
- Le jeton contient-il une date d'expiration (`exp`) ? Quelle durée de validité en découle ?
- Que se passerait-il si un attaquant volait ce jeton pendant sa durée de validité ?

### Étape 5 — Attributs des cookies et en-têtes de sécurité (10 min)

Si l'application utilise un cookie de session, examinez-le. Vérifiez ensuite les en-têtes de réponse.

*Actions*

- Dans la réponse de connexion, relevez l'en-tête `Set-Cookie`.
- Relevez les en-têtes de sécurité présents dans une page de l'application (`Content-Security-Policy`, `X-Frame-Options`, `Strict-Transport-Security`, `X-Content-Type-Options`).
- Dans l'onglet **Alerts**, repérez les alertes liées aux cookies et aux en-têtes.

*Questions*

- Le cookie porte-t-il les attributs `HttpOnly`, `Secure` et `SameSite` ? Pour chacun, quel risque apparaît en son absence ?
- Quels en-têtes de sécurité sont absents ? Quelle attaque chacun permet-il de limiter ?
- Lequel de ces points corrigeriez-vous en premier, et pourquoi ?

### Étape 6 — Fuzzing du mot de passe (10 min)

L'objectif est de vérifier si l'application limite les tentatives de connexion. Vous utiliserez une **liste courte fournie par l'enseignant** (une vingtaine de mots de passe maximum), et non une liste trouvée au hasard sur Internet.

*Actions*

- Dans **History**, sélectionnez la requête de connexion.
- Clic droit → *Attaque* → *Fuzzer* (ou *Open/Resend with Request Editor* puis *Fuzzer*).
- Sélectionnez uniquement le champ du mot de passe, puis chargez la liste fournie comme ensemble de charges.
- Lancez le fuzzing et observez les codes HTTP, la taille des réponses et le temps de réponse.

*Questions*

- Un ou plusieurs essais se distinguent-ils des autres (code HTTP, taille, contenu) ? Lequel, et pourquoi ?
- Après un grand nombre de tentatives, le serveur bloque-t-il le compte ou l'adresse IP, ou ralentit-il les réponses ?
- Quelles mesures recommanderiez-vous pour limiter ce type d'attaque (verrouillage temporaire, délai progressif, authentification à deux facteurs, mots de passe robustes) ?

### Étape 7 — Contrôle d'accès par rejeu de requêtes (10 min)

Vérifiez qu'une ressource protégée n'est pas accessible sans authentification, ou avec un identifiant qui ne vous appartient pas.

*Actions*

- Dans **History**, repérez une requête qui retourne des données liées à un utilisateur (par exemple une requête de consultation du profil ou des commandes).
- Clic droit → *Rejouer la requête* (Request Editor). Envoyez-la une première fois telle quelle, puis une seconde fois **sans** le jeton ou le cookie de session.
- Dans une troisième version, modifiez l'identifiant présent dans l'URL ou dans le corps de la requête pour tenter d'accéder à un autre compte que le vôtre.
- Comparez les réponses obtenues à chaque étape.

*Questions*

- La ressource répond-elle sans authentification ? Si oui, quelles données sont exposées ?
- Le serveur vérifie-t-il que l'identifiant demandé correspond bien à l'utilisateur connecté ?
- Quel est le nom de cette faille de sécurité, et dans quelle catégorie de l'OWASP Top 10 la classeriez-vous ?

### Étape 8 — Scan actif ciblé et rapport de constats (15 min)

Lancez un scan actif **uniquement sur la zone d'authentification**, puis rédigez une fiche de constats.

*Actions (scan)*

- Dans l'arborescence **Sites**, sélectionnez l'URL de l'application, puis *Include in Context (Default Context)*.
- Clic droit → *Attaque* → *Analyse/Balayage active* sur les URL liées à la connexion uniquement.
- Notez les alertes obtenues dans l'onglet **Alerts**.

*Actions (rapport)*

Complétez le tableau suivant pour **trois constats** au minimum :

| N° | Constat | Preuve (requête ou capture) | Niveau de risque | Recommandation |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

Pour chaque constat, indiquez si l'alerte ZAP est **confirmée** par votre test manuel, **faux positif** ou **non vérifiable**. Un faux positif est une alerte signalée par l'outil qui ne correspond pas à une vulnérabilité réelle.

*Questions de synthèse*

- Parmi vos constats, lequel présente le risque le plus élevé pour les données des utilisateurs ? Justifiez.
- Quelles alertes ZAP avez-vous écartées, et pourquoi ?
- Expliquez en deux phrases à un développeur pourquoi l'authentification ne doit pas reposer uniquement sur le masquage du mot de passe à l'écran.

## Restitution et bilan

En fin d'activité, chaque apprenti remet sa fiche de constats. L'enseignant reprend ensuite trois points en commun : la différence entre une alerte automatique et une vulnérabilité confirmée, les risques liés aux jetons de session, et l'importance du contrôle d'accès côté serveur.

## Ressources

- [Site officiel d'OWASP ZAP](https://www.zaproxy.org/)
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [OWASP Top 10 : Identification and Authentication Failures](https://owasp.org/Top10/)
