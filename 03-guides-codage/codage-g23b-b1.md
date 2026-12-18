# Guide de codage pas à pas : groupe G23B, binôme B1

Vous êtes **B1** du groupe G23B. Vos stories : US-01, US-02 (sprint 1), US-06 (sprint 2). Ce guide vous accompagne **TODO par TODO**, dans l'ordre du code de départ.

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

## US-01 : Charger un fichier de logs (S1 et S2)

**But.** Lire un flux ligne par ligne et construire un vecteur de `LogEntry`.

**Critères d'acceptation.**

- Un flux de 10 lignes valides donne 10 entrées.
- Un flux vide donne 0 entrée, sans erreur.
- Le fichier `data/exemple.log` donne 10 entrées valides et 1 rejet.

**Branche :** `feature/us-01-charger-logs` · **Fichiers :** src/journal.cpp (lireFlux) · **Tests :** Journal.FluxVide, Journal.FichierExemple

**Pour commencer.**

```
git fetch origin --prune
git switch main
git pull
git switch -c feature/us-01-charger-logs
```

### Étape 0 : écrire les tests à trous (TDD)

Dans `tests/test_journal.cpp`, complétez ces tests **avant** le code. Chaque test contient `A_COMPLETER();` : tant que vous ne l'avez pas écrit, il est **en attente** (ni vert ni rouge, la CI reste verte). Dès que vous le remplacez par vos `EXPECT_…`, il devient actif. Inspirez-vous des tests déjà écrits au-dessus. Les tests déjà écrits de la story commencent par `EN_ATTENTE(...)` : **supprimez cette ligne** pour les activer.

- `Journal.FluxAvecUneLigneInvalide` : flux Avec Une Ligne Invalide
- `Journal.LignesVidesEtFinsDeLigneWindows` : lignes Vides Et Fins De Ligne Windows
- `Journal.FichierExemple` : fichier Exemple

```
cmake -S . -B build
cmake --build build --config Release
build\Release\tests_unitaires.exe Journal.
```

### Fonction `lireFlux` (`src/journal.cpp`)

#### Étape 1 : TODO 1

**À faire.** Mettre rejetees à 0.

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Journal.`.

**Commit.** `feat: lireFlux, TODO 1 (US-01)`

#### Étape 2 : TODO 2

**À faire.** Lire chaque ligne avec std::getline(flux, ligne).

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Journal.`.

**Commit.** `feat: lireFlux, TODO 2 (US-01)`

#### Étape 3 : TODO 3

**À faire.** Enlever le '\r' final ; ignorer les lignes vides SANS les compter.

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Journal.`.

**Commit.** `feat: lireFlux, TODO 3 (US-01)`

#### Étape 4 : TODO 4

**À faire.** Appeler lireLigne : si c'est valide, ajouter l'entrée au vecteur, sinon rejetees++.

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Journal.`.

**Commit.** `feat: lireFlux, TODO 4 (US-01)`

**Pièges à éviter.** Oublier de gérer le flux vide. Compter la ligne vide comme rejetée.

### Fin de la story

1. Tous les tests `Journal.*` sont verts, zéro avertissement.
2. `git push -u origin feature/us-01-charger-logs`, ouvrez la **pull request** (modèle fourni), liez-la à la story.
3. Complétez les diagrammes liés à la story : etat-ligne-journal, uml-sequence.
4. Votre PR est relue par le binôme **B2**.

**Bloqué ?** Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué », fichier `US-01`). Toujours bloqués : levez la main.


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
4. Votre PR est relue par le binôme **B2**.

**Bloqué ?** Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué », fichier `US-02`). Toujours bloqués : levez la main.


## US-06 : Produire un rapport trié par gravité (S3)

**But.** Assembler les règles, trier les alertes (niveau décroissant, puis date), écrire le rapport (20 alertes détaillées au plus).

**Critères d'acceptation.**

- CRITIQUE, puis ELEVEE, puis MOYENNE.
- À niveau égal : par date croissante.
- Compteurs `Alertes : N (Critique=..., Elevee=..., Moyenne=...)`.
- Au-delà de 20 : `... (N alertes supplementaires)`.

**Branche :** `feature/us-06-rapport` · **Fichiers :** src/analyse.cpp, src/rapport.cpp · **Tests :** Analyser.*, Rapport.*, Integration.*

**Pour commencer.**

```
git fetch origin --prune
git switch main
git pull
git switch -c feature/us-06-rapport
```

### Étape 0 : écrire les tests à trous (TDD)

Dans `tests/test_rapport.cpp`, complétez ces tests **avant** le code. Chaque test contient `A_COMPLETER();` : tant que vous ne l'avez pas écrit, il est **en attente** (ni vert ni rouge, la CI reste verte). Dès que vous le remplacez par vos `EXPECT_…`, il devient actif. Inspirez-vous des tests déjà écrits au-dessus. Les tests déjà écrits de la story commencent par `EN_ATTENTE(...)` : **supprimez cette ligne** pour les activer.

- `Rapport.DetailDeLaPremiereAlerte` : detail De La Premiere Alerte
- `Rapport.LimiteLeDetailA20Alertes` : limite Le Detail A20 Alertes
- `Rapport.PasDeLigneSupplementaireA20Alertes` : pas De Ligne Supplementaire A20 Alertes
- `Analyser.JournalVide` : journal Vide

```
cmake -S . -B build
cmake --build build --config Release
build\Release\tests_unitaires.exe Rapport.
```

### Fonction `analyser` (`src/analyse.cpp`)

#### Étape 1 : TODO 1

**À faire.** Lancer detecterForceBrute(entrees, seuil, fenetre), detecterListeNoire et detecterHorsHoraires, et ajouter toutes les alertes dans un même vecteur (insert).

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Rapport.`.

**Commit.** `feat: analyser, TODO 1 (US-06)`

#### Étape 2 : TODO 2

**À faire.** Écrire une fonction  static bool placerAvant(const Alerte& a, const Alerte& b) (niveau le plus grave d'abord, puis horodatage le plus ancien) au-dessus de analyser.

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Rapport.`.

**Commit.** `feat: analyser, TODO 2 (US-06)`

#### Étape 3 : TODO 3

**À faire.** Trier avec std::stable_sort(debut, fin, placerAvant).

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Rapport.`.

**Commit.** `feat: analyser, TODO 3 (US-06)`

### Fonction `ecrireRapport` (`src/rapport.cpp`)

#### Étape 4 : TODO 1

**À faire.** Compter les alertes par niveau (3, 2, 1).

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Rapport.`.

**Commit.** `feat: ecrireRapport, TODO 1 (US-06)`

#### Étape 5 : TODO 2

**À faire.** Écrire l'en-tête : "=== Rapport CyberLog ===", lignes analysées et rejetées, ligne "Alertes : N (Critique=.., Elevee=.., Moyenne=..)", la durée avec std::fixed << std::setprecision(1), puis "--- Detail ---".

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Rapport.`.

**Commit.** `feat: ecrireRapport, TODO 2 (US-06)`

#### Étape 6 : TODO 3

**À faire.** Écrire les maxDetails premières alertes : [NIVEAU] t=... ip=... regle : message

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Rapport.`.

**Commit.** `feat: ecrireRapport, TODO 3 (US-06)`

#### Étape 7 : TODO 4

**À faire.** S'il y en a davantage : "... (N alertes supplementaires)".

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Rapport.`.

**Commit.** `feat: ecrireRapport, TODO 4 (US-06)`

**Pièges à éviter.** Tri croissant au lieu de décroissant. Oublier la limite de 20.

### Fin de la story

1. Tous les tests `Rapport.*` sont verts, zéro avertissement.
2. `git push -u origin feature/us-06-rapport`, ouvrez la **pull request** (modèle fourni), liez-la à la story.
3. Complétez les diagrammes liés à la story : sysml-ibd, etat-user-story.
4. Votre PR est relue par le binôme **B2**.

**Bloqué ?** Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué », fichier `US-06`). Toujours bloqués : levez la main.

