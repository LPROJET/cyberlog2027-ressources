# Guide du binôme G23B-B1

Groupe G23B (3 binômes), binôme **B1**. Dépôt du groupe : `LPROJET/cyberlog2027-g23b` (organisation LPROJET). Ce guide dit, séance par séance, **quoi faire**, **sur quelle branche** et **qui relit**.

## Vos stories

| Sprint | Story | Points | Nature | Fichiers |
|---|---|---|---|---|
| 1 | **US-01** Charger un fichier de logs | 3 | codée | src/journal.cpp (lireFlux) |
| 1 | **US-02** Ignorer et compter les lignes invalides | 2 | codée | src/journal.cpp (lireLigne) |
| 2 | **US-06** Produire un rapport trié par gravité | 3 | codée | src/analyse.cpp, src/rapport.cpp |

Total du binôme : **8 points** (les 26 points obligatoires sont répartis entre les binômes du groupe).

## Rôles

- Votre PR est relue par **B2** ; vous relisez la PR de **B3**.
- Scrum Master : **S1, S4**.
- Recette (S4) : vous rejouez **CR-01 à CR-07** du cahier de recette.

## Séance par séance

### S1 : Analyse, backlog, dépôt (ven. 8/01)

- **Lire l'extrait de journal et le cahier des charges** (tous) : Lire data/exemple.log (horodatage;ip;utilisateur;evenement;resultat), répondre aux questions de docs/02-analyse.md. L'enseignante répond en client.
- **Backlog : estimer et ordonner avec le Product Owner** (tous) : 14 stories, 26 points obligatoires. Critères d'acceptation mesurables, ordre des priorités (docs/04-backlog.md).
- **Répartir les stories par niveau** (tous) : Une ou deux stories par binôme et par sprint, tableau de répartition rempli (guide-equipes-et-roles.md).
- **Diagrammes de cadrage (collectifs)** (tous) : Cas d'utilisation, exigences, déploiement de la CI, blocs : version « à compléter », sur papier ou Visual Paradigm.
- **Créer le dépôt du groupe** (B1) : Depuis le modèle cyberlog2027-etudiant dans l'organisation LPROJET, nom cyberlog2027-g23b ; ajouter les binômes et l'enseignante ; tableau Kanban et issues.
- **Première story : branche et premier test** (B1) : Cloner, ouvrir le dossier dans Visual Studio, compiler, lancer tests_unitaires, créer la branche de US-01 et compléter un premier test « à trous ». Branche : `feature/us-01-charger-logs`.

### S2 : Sprint 1 : US-01 à US-04, US-10 (ven. 15/01)

- **US-01 : Charger un fichier de logs** (B1) : Test d'abord, un commit par petite étape. Lire un flux ligne par ligne et construire un vecteur de LogEntry. Branche : `feature/us-01-charger-logs`. Relue par B2.
- **US-02 : Ignorer et compter les lignes invalides** (B1) : Test d'abord, un commit par petite étape. Rendre lireLigne strict : 5 champs, horodatage entièrement numérique, événement et résultat connus, IP non vide ; compter les rejets. Branche : `feature/us-02-lignes-invalides`. Relue par B2.
- **Relire la PR de B3** (B1) : Lire les tests, au moins 2 commentaires utiles, approuver quand la CI est verte.
- **Revue R1 (non notée)** (tous) : L'enseignante situe chaque binôme (niveaux 1 à 4) et pose des questions orales.
- **Rétrospective du sprint 1** (tous) : Commencer / arrêter / continuer, une action décidée (docs/08-retrospectives.md).

### S3 : Sprint 2, début : US-05, US-06, US-11 (mar. 19/01)

- **US-06 : Produire un rapport trié par gravité** (B1) : Test d'abord. Assembler les règles, trier les alertes (niveau décroissant, puis date), écrire le rapport (20 alertes détaillées au plus). Branche : `feature/us-06-rapport`. Relue par B2.
- **Relire la PR de B3** (B1) : Lire les tests, au moins 2 commentaires utiles, approuver quand la CI est verte.
- **Planning du sprint 2** (tous) : Vérifier la répartition des stories du sprint 2 et les dépendances (US-06 avant US-11).

### S3 bis : Sprint 2, milieu : US-13 threads, mutex, sémaphore (ven. 22/01)

- **Terminer le sprint 2 : fiche d'expérience et Doxygen** (B1) : Suivre l'expérience de US-13 (demo_threads), terminer la story de S3, documenter en Doxygen, mettre le diagramme du binôme à jour.
- **Relire la PR de B3** (B1) : Lire les tests, au moins 2 commentaires utiles, approuver quand la CI est verte.
- **Fiche d'expérience threads** (tous) : demo_threads : prédire, observer, noter le résultat ; lire la sortie de ThreadSanitizer (guide-threads-mutex-semaphore.md).

### S4 : Sprint 2, fin : US-14 serveur, revue R2, conception (mar. 26/01)

- **Dossier de conception : diagrammes du binôme** (B1) : Tous les diagrammes du binôme complétés, texte de description, intégrés à docs/03-conception.md. Branche : `docs/b1-conception`. Relue par B2.
- **Relire la PR de B3** (B1) : Lire les tests, au moins 2 commentaires utiles, approuver quand la CI est verte.
- **Revue R2 (non notée)** (tous) : L'enseignante situe chaque binôme (niveaux 1 à 4) sur le code, Git et les tests.
- **Doxygen : documentation générée sans avertissement** (tous) : Lancer doxygen, corriger les avertissements, vérifier le job de CI (guide-doxygen.md).
- **Rejouer CR-01 à CR-07 en Release** (B1) : Recette : jouer ces cas du cahier (docs/06-cahier-recette.md), preuves à l'appui ; chaque KO devient une issue, un test, une correction. Branche : `fix/<sujet>`.
- **Recette jouée en Release** (tous) : Jouer le cahier de recette (docs/06-cahier-recette.md), preuves à l'appui ; chaque KO devient une issue, un test, une correction.
- **Rétrospective du sprint 2** (tous) : Commencer / arrêter / continuer, une action décidée ; vélocité 13 / 13.
- **Page personnelle de soutenance** (tous) : Chaque étudiant prépare sa page : story, tests, un diagramme, une décision de conception, une difficulté.

### S5 : Soutenances (ven. 29/01)

- **Soutenance individuelle (10 min)** (B1) : Chaque étudiant du binôme présente sa page personnelle, en français, sans anglais ; la page commune du binôme reste disponible.
- **Ordre de passage et élèves en attente** (tous) : Feuille de passage affichée ; les élèves en attente restent dans la salle.
- **Tag et fin du projet** (tous) : Tag v1.0.0 sur main, dépôt propre, issues fermées.

## Fiches et guides à ouvrir

- Fiche **US-01** : `docs/stories/US-01.md`
- Fiche **US-02** : `docs/stories/US-02.md`
- Fiche **US-06** : `docs/stories/US-06.md`
- `guide-git-github.md` (Git en console), `guide-branches-et-todo.md`, `guide-equipes-et-roles.md`.
- Threads et mutex : `guide-threads-mutex-semaphore.md` (avant la S3 bis) ; serveur : `guide-serveur-tcp.md` (S4) ; Doxygen : `guide-doxygen.md`.

## Definition of Done

Compile sans avertissement · tests verts en local et en CI (aucun test de la story « en attente ») · code public commenté en Doxygen · PR relue et approuvée · issue fermée · carte dans *Terminé* · story acceptée par le Product Owner.

## Bloqué ?

Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué », dossier `docs/si-bloque/`). Toujours bloqués : levez la main. Méthode des tests : `docs/guides/guide-ecrire-des-tests.md`.

## Si vous êtes en retard

Dites-le au point de séance. Le mercredi (accompagnement) sert au rattrapage. Les stories « fournies » (US-10, US-11, US-13, US-14) rattrapent le retard : leur code existe sur les branches `fourni/`.
