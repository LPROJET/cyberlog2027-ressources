# Guide de codage pas à pas : groupe G14B, binôme B2

Vous êtes **B2** du groupe G14B. Vos stories : US-02 (sprint 1), US-05 (sprint 2). Ce guide vous accompagne **TODO par TODO**, dans l'ordre du code de départ.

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

## US-02 : Ignorer et compter les lignes invalides (S1 et S2)

**But.** Rendre `lireLigne` strict : 5 champs, horodatage entièrement numérique, événement et résultat connus, IP non vide ; compter les rejets.

**Critères d'acceptation.**

- Une ligne corrompue sur 11 : 10 entrées, 1 rejet.
- Une ligne vide est ignorée, non comptée.
- `\r` final accepté (fins de ligne Windows).

**Branche :** `feature/us-02-lignes-invalides` · **Fichiers :** src/journal.cpp (lireLigne) · **Tests :** Journal.* (11 autres tests)

**Pour commencer.**

```
git fetch origin --prune
git switch main
git pull
git switch -c feature/us-02-lignes-invalides
```

### Étape 0 : écrire les tests à trous (TDD)

Dans `tests/test_journal.cpp`, complétez ces tests **avant** le code. Chaque test contient `A_COMPLETER();` : tant que vous ne l'avez pas écrit, il est **en attente** (ni vert ni rouge, la CI reste verte). Dès que vous le remplacez par vos `EXPECT_…`, il devient actif. Inspirez-vous des tests déjà écrits au-dessus. Les tests déjà écrits de la story commencent par `EN_ATTENTE(...)` : **supprimez cette ligne** pour les activer.

- `Journal.TropPeuDeChamps` : trop Peu De Champs
- `Journal.TropDeChamps` : trop De Champs
- `Journal.HorodatageNonNumerique` : horodatage Non Numerique
- `Journal.HorodatagePartiellementNumerique` : horodatage Partiellement Numerique
- `Journal.EvenementInconnu` : evenement Inconnu
- `Journal.ResultatInconnu` : resultat Inconnu
- `Journal.IpVide` : ip Vide
- `Journal.FinDeLigneWindows` : fin De Ligne Windows

```
cmake -S . -B build
cmake --build build --config Release
build\Release\tests_unitaires.exe Journal.
```

### Fonction `lireLigne` (`src/journal.cpp`)

#### Étape 1 : TODO 1

**À faire.** (US-02) Copier la ligne dans une variable et enlever le '\r' final s'il existe.

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Journal.`.

**Commit.** `feat: lireLigne, TODO 1 (US-02)`

#### Étape 2 : TODO 2

**À faire.** (US-02) Champ 0 : estNombre(...) ; champs 1 et 2 : non vides.

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Journal.`.

**Commit.** `feat: lireLigne, TODO 2 (US-02)`

#### Étape 3 : TODO 3

**À faire.** (US-02) Champ 3 : LOGIN, LOGOUT, FILE_ACCESS ou SUDO ; champ 4 : SUCCESS ou FAIL.

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Journal.`.

**Commit.** `feat: lireLigne, TODO 3 (US-02)`

**Pièges à éviter.** Accepter `123abc` comme horodatage. Oublier `\r` : le fichier Windows est rejeté.

### Fin de la story

1. Tous les tests `Journal.*` sont verts, zéro avertissement.
2. `git push -u origin feature/us-02-lignes-invalides`, ouvrez la **pull request** (modèle fourni), liez-la à la story.
3. Complétez les diagrammes liés à la story : etat-ligne-journal, uml-sequence.
4. Votre PR est relue par le binôme **B3**.

**Bloqué ?** Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué », fichier `US-02`). Toujours bloqués : levez la main.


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
4. Votre PR est relue par le binôme **B3**.

**Bloqué ?** Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué », fichier `US-05`). Toujours bloqués : levez la main.

