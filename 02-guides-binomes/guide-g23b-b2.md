# Guide du binôme G23B-B2

Groupe G23B (3 binômes), binôme **B2**. Dépôt du groupe : `LPROJET/cyberlog2027-g23b` (organisation LPROJET). Ce guide dit, séance par séance, **quoi faire**, **sur quelle branche** et **qui relit**.

## Vos stories

| Sprint | Story | Points | Nature | Fichiers |
|---|---|---|---|---|
| 1 | **US-03** Détecter la force brute (version simple) | 5 | codée | src/forcebrute.cpp |
| 2 | **US-11** Détecter une connexion réussie juste après des échecs | 2 | fournie (intégrer et expliquer) | src/compromission.cpp (fourni), src/analyse.cpp |
| 2 | **US-13** Observer threads, mutex et sémaphore | 3 | fournie (observer et expliquer) | src/parallele.*, src/compteur.*, src/semaphore.* (fournis), outils/demo_threads.cpp |

Total du binôme : **10 points** (les 26 points obligatoires sont répartis entre les binômes du groupe).

## Rôles

- Votre PR est relue par **B3** ; vous relisez la PR de **B1**.
- Scrum Master : **S2**.
- Recette (S4) : vous rejouez **CR-08 à CR-14** du cahier de recette.

## Séance par séance

### S1 : Analyse, backlog, dépôt (ven. 8/01)

- **Lire l'extrait de journal et le cahier des charges** (tous) : Lire data/exemple.log (horodatage;ip;utilisateur;evenement;resultat), répondre aux questions de docs/02-analyse.md. L'enseignante répond en client.
- **Backlog : estimer et ordonner avec le Product Owner** (tous) : 14 stories, 26 points obligatoires. Critères d'acceptation mesurables, ordre des priorités (docs/04-backlog.md).
- **Répartir les stories par niveau** (tous) : Une ou deux stories par binôme et par sprint, tableau de répartition rempli (guide-equipes-et-roles.md).
- **Diagrammes de cadrage (collectifs)** (tous) : Cas d'utilisation, exigences, déploiement de la CI, blocs : version « à compléter », sur papier ou Visual Paradigm.
- **Première story : branche et premier test** (B2) : Cloner, ouvrir le dossier dans Visual Studio, compiler, lancer tests_unitaires, créer la branche de US-03 et compléter un premier test « à trous ». Branche : `feature/us-03-force-brute`.

### S2 : Sprint 1 : US-01 à US-04, US-10 (ven. 15/01)

- **US-03 : Détecter la force brute (version simple)** (B2) : Test d'abord, un commit par petite étape. 5 échecs LOGIN de la même IP dans une fenêtre de 60 s : une alerte ELEVEE par IP. Branche : `feature/us-03-force-brute`. Relue par B3.
- **Relire la PR de B1** (B2) : Lire les tests, au moins 2 commentaires utiles, approuver quand la CI est verte.
- **Revue R1 (non notée)** (tous) : L'enseignante situe chaque binôme (niveaux 1 à 4) et pose des questions orales.
- **Rétrospective du sprint 1** (tous) : Commencer / arrêter / continuer, une action décidée (docs/08-retrospectives.md).

### S3 : Sprint 2, début : US-05, US-06, US-11 (mar. 19/01)

- **US-11 : intégrer et expliquer** (B2) : Fusionner la branche fournie, ajouter l'appel dans analyser, passer Integration.FichierExemple de 3 à 4 alertes, expliquer « rafale » et fenêtre. Branche : `fourni/US-11-succes-apres-echecs (à fusionner)`. Relue par B3.
- **Relire la PR de B1** (B2) : Lire les tests, au moins 2 commentaires utiles, approuver quand la CI est verte.
- **Planning du sprint 2** (tous) : Vérifier la répartition des stories du sprint 2 et les dépendances (US-06 avant US-11).

### S3 bis : Sprint 2, milieu : US-13 threads, mutex, sémaphore (ven. 22/01)

- **US-13 : observer threads, mutex et sémaphore** (B2) : Fusionner la branche fournie, lancer demo_threads, prédire puis observer (avec et sans mutex, parking à 2 places), lire ThreadSanitizer, expliquer. Branche : `fourni/US-13-threads-mutex-semaphore (à fusionner)`. Relue par B3.
- **Relire la PR de B1** (B2) : Lire les tests, au moins 2 commentaires utiles, approuver quand la CI est verte.
- **Fiche d'expérience threads** (tous) : demo_threads : prédire, observer, noter le résultat ; lire la sortie de ThreadSanitizer (guide-threads-mutex-semaphore.md).

### S4 : Sprint 2, fin : US-14 serveur, revue R2, conception (mar. 26/01)

- **Dossier de conception : diagrammes du binôme** (B2) : Tous les diagrammes du binôme complétés, texte de description, intégrés à docs/03-conception.md. Branche : `docs/b2-conception`. Relue par B3.
- **Relire la PR de B1** (B2) : Lire les tests, au moins 2 commentaires utiles, approuver quand la CI est verte.
- **Revue R2 (non notée)** (tous) : L'enseignante situe chaque binôme (niveaux 1 à 4) sur le code, Git et les tests.
- **Doxygen : documentation générée sans avertissement** (tous) : Lancer doxygen, corriger les avertissements, vérifier le job de CI (guide-doxygen.md).
- **Rejouer CR-08 à CR-14 en Release** (B2) : Recette : jouer ces cas du cahier (docs/06-cahier-recette.md), preuves à l'appui ; chaque KO devient une issue, un test, une correction. Branche : `fix/<sujet>`.
- **Recette jouée en Release** (tous) : Jouer le cahier de recette (docs/06-cahier-recette.md), preuves à l'appui ; chaque KO devient une issue, un test, une correction.
- **Rétrospective du sprint 2** (tous) : Commencer / arrêter / continuer, une action décidée ; vélocité 13 / 13.
- **Page personnelle de soutenance** (tous) : Chaque étudiant prépare sa page : story, tests, un diagramme, une décision de conception, une difficulté.

### S5 : Soutenances (ven. 29/01)

- **Soutenance individuelle (10 min)** (B2) : Chaque étudiant du binôme présente sa page personnelle, en français, sans anglais ; la page commune du binôme reste disponible.
- **Ordre de passage et élèves en attente** (tous) : Feuille de passage affichée ; les élèves en attente restent dans la salle.
- **Tag et fin du projet** (tous) : Tag v1.0.0 sur main, dépôt propre, issues fermées.

## Fiches et guides à ouvrir

- Fiche **US-03** : `docs/stories/US-03.md`
- Fiche **US-11** : `docs/stories/US-11.md`
- Fiche **US-13** : `docs/stories/US-13.md`
- `guide-git-github.md` (Git en console), `guide-branches-et-todo.md`, `guide-equipes-et-roles.md`.
- Threads et mutex : `guide-threads-mutex-semaphore.md` (avant la S3 bis) ; serveur : `guide-serveur-tcp.md` (S4) ; Doxygen : `guide-doxygen.md`.

## Definition of Done

Compile sans avertissement · tests verts en local et en CI (aucun test de la story « en attente ») · code public commenté en Doxygen · PR relue et approuvée · issue fermée · carte dans *Terminé* · story acceptée par le Product Owner.

## Bloqué ?

Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué », dossier `docs/si-bloque/`). Toujours bloqués : levez la main. Méthode des tests : `docs/guides/guide-ecrire-des-tests.md`.

## Si vous êtes en retard

Dites-le au point de séance. Le mercredi (accompagnement) sert au rattrapage. Les stories « fournies » (US-10, US-11, US-13, US-14) rattrapent le retard : leur code existe sur les branches `fourni/`.
