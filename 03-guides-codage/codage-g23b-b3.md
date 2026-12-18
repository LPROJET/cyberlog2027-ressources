# Guide de codage pas à pas : groupe G23B, binôme B3

Vous êtes **B3** du groupe G23B. Vos stories : US-04, US-10 (sprint 1), US-05, US-14 (sprint 2). Ce guide vous accompagne **TODO par TODO**, dans l'ordre du code de départ.

**Règles de travail**

- Pilote et copilote : l'un tape, l'autre relit et réfléchit. Échangez les rôles toutes les 30 minutes.
- Un TODO = un petit pas : compilez, lancez les tests de la story, **committez**. Zéro avertissement du compilateur.
- Lisez le test d'abord : un test rouge dit exactement ce qui est attendu. Un test « en attente » n'est pas encore actif : supprimez sa ligne `EN_ATTENTE` quand vous commencez la story.
- Commit : `type: ce qui change (US-xx)` avec `feat`, `fix`, `test`, `docs`, `refactor` ou `chore`. Un commit par petit pas.
- Git en console. Visual Studio sert à ouvrir le dossier, compiler et déboguer.

**Compiler et lancer les tests** (invite *Developer Command Prompt for VS 2022*, dans le dossier du dépôt) :

```
cmake -S . -B build
cmake --build build --config Release
build\Release\tests_unitaires.exe Journal.
```

Si `build\Release\` n'existe pas, essayez `build\tests_unitaires.exe`. `ctest` n'affiche qu'un seul test : c'est normal, tous les tests sont dans un seul exécutable.

**En retard ?** Dites-le au point de séance : les branches `depart-seance-3`, `depart-seance-3bis`, `depart-seance-4` et `depart-seance-5` sont des points de reprise (voir `guide-branches-et-todo.md`).

## US-04 : Détecter une IP de la liste noire (S1 et S2)

**But.** Un événement venant d'une IP de la liste noire : une alerte CRITIQUE par IP.

**Critères d'acceptation.**

- IP vue 3 fois : 1 alerte.
- IP non listée : aucune.
- Liste vide : aucune.

**Branche :** `feature/us-04-liste-noire` · **Fichiers :** src/regles.cpp (detecterListeNoire) · **Tests :** ListeNoire.* (3 tests)

**Pour commencer.**

```
git fetch origin --prune
git switch main
git pull
git switch -c feature/us-04-liste-noire
```

### Étape 0 : écrire les tests à trous (TDD)

Dans `tests/test_regles.cpp`, complétez ces tests **avant** le code. Chaque test contient `A_COMPLETER();` : tant que vous ne l'avez pas écrit, il est **en attente** (ni vert ni rouge, la CI reste verte). Dès que vous le remplacez par vos `EXPECT_…`, il devient actif. Inspirez-vous des tests déjà écrits au-dessus. Les tests déjà écrits de la story commencent par `EN_ATTENTE(...)` : **supprimez cette ligne** pour les activer.

- `ListeNoire.IpNonListee` : ip Non Listee
- `ListeNoire.ListeVide` : liste Vide

```
cmake -S . -B build
cmake --build build --config Release
build\Release\tests_unitaires.exe ListeNoire.
```

### Fonction `detecterListeNoire` (`src/regles.cpp`)

#### Étape 1 : TODO 1

**À faire.** Pour chaque entrée : si son IP est dans listeNoire (contient) et pas encore signalée,

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe ListeNoire.`.

**Commit.** `feat: detecterListeNoire, TODO 1 (US-04)`

#### Étape 2 : TODO 2

**À faire.** ajouter creerAlerte(3, "ListeNoire", e.ip, "adresse IP de la liste noire : " + e.ip, e.horodatage)

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe ListeNoire.`.

**Commit.** `feat: detecterListeNoire, TODO 2 (US-04)`

#### Étape 3 : TODO 3

**À faire.** et mémoriser l'IP (une seule alerte par IP).

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe ListeNoire.`.

**Commit.** `feat: detecterListeNoire, TODO 3 (US-04)`

**Pièges à éviter.** Une alerte par ligne au lieu d'une par IP.

### Fin de la story

1. Tous les tests `ListeNoire.*` sont verts, zéro avertissement.
2. `git push -u origin feature/us-04-liste-noire`, ouvrez la **pull request** (modèle fourni), liez-la à la story.
3. Complétez les diagrammes liés à la story : etat-pull-request, etat-fichier-git.
4. Votre PR est relue par le binôme **B1**.

**Bloqué ?** Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué », fichier `US-04`). Toujours bloqués : levez la main.


## US-10 : Intégration continue (S1 et S2)

**But.** La CI est **fournie**. Votre travail : vérifier qu'elle tourne sur votre dépôt, provoquer volontairement un test rouge sur une branche, observer la croix, puis corriger.

**Critères d'acceptation.**

- Une PR affiche les coches Linux et Windows.
- Un test cassé donne une croix rouge, la fusion est déconseillée.

**Branche :** `(fournie : CI du squelette)` · **Fichiers :** .github/workflows/ci.yml (fourni) · **Tests :** CI verte sur la première PR

La CI est **fournie** dans `.github/workflows/ci.yml`. Votre travail : ouvrir une première pull request, lire les étapes du job, expliquer pourquoi la coche est verte ou la croix rouge. Diagramme : etat-execution-ci.

**Besoin de comprendre le code fourni ?** Essayez d'abord 15 minutes seuls, puis ouvrez le guide de cette story (étiquette « si bloqué », fichier `US-10`). Toujours bloqués : levez la main.


## US-05 : Détecter les connexions hors horaires (S3)

**But.** Un `LOGIN` **réussi** dont l'heure UTC est `< 7` ou `>= 20` : une alerte MOYENNE par connexion.

**Critères d'acceptation.**

- 03:00 : alerte.
- 07:00 et 08:00 : non.
- 19:59:59 : non ; 20:00 : oui.
- Un échec ou un `LOGOUT` : non.

**Branche :** `feature/us-05-hors-horaires` · **Fichiers :** src/regles.cpp (detecterHorsHoraires) · **Tests :** HorsHoraires.* (7 tests)

**Pour commencer.**

```
git fetch origin --prune
git switch main
git pull
git switch -c feature/us-05-hors-horaires
```

### Étape 0 : écrire les tests à trous (TDD)

Dans `tests/test_regles.cpp`, complétez ces tests **avant** le code. Chaque test contient `A_COMPLETER();` : tant que vous ne l'avez pas écrit, il est **en attente** (ni vert ni rouge, la CI reste verte). Dès que vous le remplacez par vos `EXPECT_…`, il devient actif. Inspirez-vous des tests déjà écrits au-dessus. Les tests déjà écrits de la story commencent par `EN_ATTENTE(...)` : **supprimez cette ligne** pour les activer.

- `HorsHoraires.PasDAlerteA8h` : pas DAlerte A8h
- `HorsHoraires.PasDAlerteA19h59m59` : pas DAlerte A19h59m59
- `HorsHoraires.AlerteA20hPile` : alerte A20h Pile
- `HorsHoraires.UnEchecNeDeclenchePas` : un Echec Ne Declenche Pas
- `HorsHoraires.UneDeconnexionNeDeclenchePas` : une Deconnexion Ne Declenche Pas

```
cmake -S . -B build
cmake --build build --config Release
build\Release\tests_unitaires.exe HorsHoraires.
```

### Fonction `detecterHorsHoraires` (`src/regles.cpp`)

#### Étape 1 : TODO 1

**À faire.** Pour chaque entrée qui est un LOGIN réussi (evenement "LOGIN" et resultat "SUCCESS") :

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe HorsHoraires.`.

**Commit.** `feat: detecterHorsHoraires, TODO 1 (US-05)`

#### Étape 2 : TODO 2

**À faire.** calculer heure = heureUtc(e.horodatage) ;

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe HorsHoraires.`.

**Commit.** `feat: detecterHorsHoraires, TODO 2 (US-05)`

#### Étape 3 : TODO 3

**À faire.** si heure < heureDebut ou heure >= heureFin : creerAlerte(1, "HorsHoraires", e.ip, message, e.horodatage) avec le message  "connexion de " + utilisateur + " a " + heure + " h UTC (hors horaires)".

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe HorsHoraires.`.

**Commit.** `feat: detecterHorsHoraires, TODO 3 (US-05)`

**Pièges à éviter.** `<= 7` au lieu de `< 7`. Compter les échecs.

### Fin de la story

1. Tous les tests `HorsHoraires.*` sont verts, zéro avertissement.
2. `git push -u origin feature/us-05-hors-horaires`, ouvrez la **pull request** (modèle fourni), liez-la à la story.
3. Complétez les diagrammes liés à la story : sysml-etats, uml-activite.
4. Votre PR est relue par le binôme **B1**.

**Bloqué ?** Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué », fichier `US-05`). Toujours bloqués : levez la main.


## US-14 : Exploiter un serveur TCP de collecte (S4)

**But.** Le serveur est **fourni** (branche `fourni/US-14-serveur-tcp`). Votre travail : le compiler, le lancer, dialoguer avec `client`, lancer `rafale 4 20000`, comparer **`serveur`** et **`serveur_sans_mutex`**, et expliquer.

**Critères d'acceptation.**

- `PING` → `PONG` ; `LOG` valide → `OK`, invalide → `REJET` ; `STATS` ; `QUIT` → `BYE`.
- `rafale 4 20000` : `STATS requetes=80005`.
- Avec `serveur_sans_mutex` : un total inférieur (varie).

**Branche :** `fourni/US-14-serveur-tcp` · **Fichiers :** app/serveur.cpp, outils/client.cpp, outils/rafale.cpp (fournis) · **Tests :** Protocole.* ; en réel : rafale 4 20000

**Pour commencer.** Le code est **fourni** ; votre travail est de l'**intégrer**, de le **tester** et de l'**expliquer**.

1. `git merge origin/fourni/US-14-serveur-tcp` dans une branche `feature/us-14-integration`.
2. Compilez `serveur`, `client`, `rafale` ; lancez le serveur dans une console, puis `client` dans une autre (`PING`, `LOG`, `STATS`, `QUIT`).
3. Lancez `rafale 4 20000` : le serveur doit répondre `STATS requetes=80005`. Comparez avec `serveur_sans_mutex`.
4. Complétez la fiche d'exploitation et les diagrammes de la story.

**Pièges à éviter.** Port 5000 déjà utilisé. Croire que « sans mutex » plante : il **perd** des requêtes sans erreur visible.

**Diagrammes :** uml-sequence-serveur, uml-deploiement-reseau, etat-connexion-client. Votre PR est relue par **B1**.

**Besoin de comprendre le code fourni ?** Essayez d'abord 15 minutes seuls, puis ouvrez le guide de cette story (étiquette « si bloqué », fichier `US-14`). Toujours bloqués : levez la main.

