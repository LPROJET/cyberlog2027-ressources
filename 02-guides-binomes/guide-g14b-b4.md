# Guide du binôme G14B-B4

Groupe G14B (4 binômes), binôme **B4**. Dépôt du groupe : `LPROJET/cyberlog2027-g14b` (organisation LPROJET). Ce guide dit, séance par séance, **quoi faire**, **sur quelle branche** et **qui relit**.

## Vos stories

| Sprint | Story | Points | Nature | Fichiers |
|---|---|---|---|---|
| 1 | **US-04** Détecter une IP de la liste noire | 2 | codée | src/regles.cpp (detecterListeNoire) |
| 1 | **US-10** Intégration continue | 1 | fournie (vérifier et expliquer) | .github/workflows/ci.yml (fourni) |
| 2 | **US-13** Observer threads, mutex et sémaphore | 3 | fournie (observer et expliquer) | src/parallele.*, src/compteur.*, src/semaphore.* (fournis), outils/demo_threads.cpp |
| 2 | **US-14** Exploiter un serveur TCP de collecte | 2 | fournie (exploiter et expliquer) | app/serveur.cpp, outils/client.cpp, outils/rafale.cpp (fournis) |

Total du binôme : **8 points** (les 26 points obligatoires sont répartis entre les binômes du groupe).

## Rôles

- Votre PR est relue par **B1** ; vous relisez la PR de **B3**.
- Scrum Master : **S4**.
- Recette (S4) : vous rejouez **CR-16 à CR-21** du cahier de recette.

## Séance par séance

### S1 : Analyse, backlog, dépôt (ven. 8/01)

- **Lire l'extrait de journal et le cahier des charges** (tous) : Lire data/exemple.log (horodatage;ip;utilisateur;evenement;resultat), répondre aux questions de docs/02-analyse.md. L'enseignante répond en client.
- **Backlog : estimer et ordonner avec le Product Owner** (tous) : 14 stories, 26 points obligatoires. Critères d'acceptation mesurables, ordre des priorités (docs/04-backlog.md).
- **Répartir les stories par niveau** (tous) : Une ou deux stories par binôme et par sprint, tableau de répartition rempli (guide-equipes-et-roles.md).
- **Diagrammes de cadrage (collectifs)** (tous) : Cas d'utilisation, exigences, déploiement de la CI, blocs : version « à compléter », sur papier ou Visual Paradigm.
- **Première story : branche et premier test** (B4) : Cloner, ouvrir le dossier dans Visual Studio, compiler, lancer tests_unitaires, créer la branche de US-04 et compléter un premier test « à trous ». Branche : `feature/us-04-liste-noire`.

### S2 : Sprint 1 : US-01 à US-04, US-10 (ven. 15/01)

- **US-04 : Détecter une IP de la liste noire** (B4) : Test d'abord, un commit par petite étape. Un événement venant d'une IP de la liste noire : une alerte CRITIQUE par IP. Branche : `feature/us-04-liste-noire`. Relue par B1.
- **US-10 : vérifier la CI et provoquer un test rouge** (B4) : La CI est fournie. Voir les coches Linux et Windows sur la première PR, casser un test sur une branche, lire le journal, corriger.
- **Relire la PR de B3** (B4) : Lire les tests, au moins 2 commentaires utiles, approuver quand la CI est verte.
- **Revue R1 (non notée)** (tous) : L'enseignante situe chaque binôme (niveaux 1 à 4) et pose des questions orales.
- **Rétrospective du sprint 1** (tous) : Commencer / arrêter / continuer, une action décidée (docs/08-retrospectives.md).

### S3 : Sprint 2, début : US-05, US-06, US-11 (mar. 19/01)

- **Diagramme du binôme et Doxygen** (B4) : Compléter un diagramme lié à une story du sprint 1 et commenter en Doxygen le code public du binôme. Branche : `docs/b4-s3`.
- **Relire la PR de B3** (B4) : Lire les tests, au moins 2 commentaires utiles, approuver quand la CI est verte.
- **Planning du sprint 2** (tous) : Vérifier la répartition des stories du sprint 2 et les dépendances (US-06 avant US-11).

### S3 bis : Sprint 2, milieu : US-13 threads, mutex, sémaphore (ven. 22/01)

- **US-13 : observer threads, mutex et sémaphore** (B4) : Fusionner la branche fournie, lancer demo_threads, prédire puis observer (avec et sans mutex, parking à 2 places), lire ThreadSanitizer, expliquer. Branche : `fourni/US-13-threads-mutex-semaphore (à fusionner)`. Relue par B1.
- **Relire la PR de B3** (B4) : Lire les tests, au moins 2 commentaires utiles, approuver quand la CI est verte.
- **Fiche d'expérience threads** (tous) : demo_threads : prédire, observer, noter le résultat ; lire la sortie de ThreadSanitizer (guide-threads-mutex-semaphore.md).

### S4 : Sprint 2, fin : US-14 serveur, revue R2, conception (mar. 26/01)

- **US-14 : exploiter le serveur TCP** (B4) : Fusionner la branche fournie, lancer serveur et client, rafale 4 20000 (STATS requetes=80005), comparer serveur et serveur_sans_mutex, expliquer sémaphore (4 places) et mutex. Branche : `fourni/US-14-serveur-tcp (à fusionner)`. Relue par B1.
- **Relire la PR de B3** (B4) : Lire les tests, au moins 2 commentaires utiles, approuver quand la CI est verte.
- **Revue R2 (non notée)** (tous) : L'enseignante situe chaque binôme (niveaux 1 à 4) sur le code, Git et les tests.
- **Doxygen : documentation générée sans avertissement** (tous) : Lancer doxygen, corriger les avertissements, vérifier le job de CI (guide-doxygen.md).
- **Rejouer CR-16 à CR-21 en Release** (B4) : Recette : jouer ces cas du cahier (docs/06-cahier-recette.md), preuves à l'appui ; chaque KO devient une issue, un test, une correction. Branche : `fix/<sujet>`.
- **Recette jouée en Release** (tous) : Jouer le cahier de recette (docs/06-cahier-recette.md), preuves à l'appui ; chaque KO devient une issue, un test, une correction.
- **Rétrospective du sprint 2** (tous) : Commencer / arrêter / continuer, une action décidée ; vélocité 13 / 13.
- **Page personnelle de soutenance** (tous) : Chaque étudiant prépare sa page : story, tests, un diagramme, une décision de conception, une difficulté.

### S5 : Soutenances (ven. 29/01)

- **Soutenance individuelle (10 min)** (B4) : Chaque étudiant du binôme présente sa page personnelle, en français, sans anglais ; la page commune du binôme reste disponible.
- **Ordre de passage et élèves en attente** (tous) : Feuille de passage affichée ; les élèves en attente restent dans la salle.
- **Tag et fin du projet** (tous) : Tag v1.0.0 sur main, dépôt propre, issues fermées.

## Fiches et guides à ouvrir

- Fiche **US-04** : `docs/stories/US-04.md`
- Fiche **US-10** : `docs/stories/US-10.md`
- Fiche **US-13** : `docs/stories/US-13.md`
- Fiche **US-14** : `docs/stories/US-14.md`
- `guide-git-github.md` (Git en console), `guide-branches-et-todo.md`, `guide-equipes-et-roles.md`.
- Threads et mutex : `guide-threads-mutex-semaphore.md` (avant la S3 bis) ; serveur : `guide-serveur-tcp.md` (S4) ; Doxygen : `guide-doxygen.md`.

## Definition of Done

Compile sans avertissement · tests verts en local et en CI (aucun test de la story « en attente ») · code public commenté en Doxygen · PR relue et approuvée · issue fermée · carte dans *Terminé* · story acceptée par le Product Owner.

## Bloqué ?

Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué », dossier `docs/si-bloque/`). Toujours bloqués : levez la main. Méthode des tests : `docs/guides/guide-ecrire-des-tests.md`.

## Si vous êtes en retard

Dites-le au point de séance. Le mercredi (accompagnement) sert au rattrapage. Les stories « fournies » (US-10, US-11, US-13, US-14) rattrapent le retard : leur code existe sur les branches `fourni/`.
