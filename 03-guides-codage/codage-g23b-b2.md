# Guide de codage pas à pas : groupe G23B, binôme B2

Vous êtes **B2** du groupe G23B. Vos stories : US-03 (sprint 1), US-11, US-13 (sprint 2). Ce guide vous accompagne **TODO par TODO**, dans l'ordre du code de départ.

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

## US-03 : Détecter la force brute (version simple) (S1 et S2)

**But.** 5 échecs `LOGIN` de la même IP dans une fenêtre de 60 s : une alerte ELEVEE par IP.

**Critères d'acceptation.**

- 5 échecs en 40 s : 1 alerte.
- 4 échecs : aucune.
- 5 échecs en 59 s : alerte ; en 60 s : aucune (fin exclue).
- Journal dans le désordre : même résultat.
- Une seule alerte par IP, même avec 10 échecs.

**Branche :** `feature/us-03-force-brute` · **Fichiers :** src/forcebrute.cpp · **Tests :** ForceBrute.* (10 tests)

**Pour commencer.**

```
git fetch origin --prune
git switch main
git pull
git switch -c feature/us-03-force-brute
```

### Étape 0 : écrire les tests à trous (TDD)

Dans `tests/test_forcebrute.cpp`, complétez ces tests **avant** le code. Chaque test contient `A_COMPLETER();` : tant que vous ne l'avez pas écrit, il est **en attente** (ni vert ni rouge, la CI reste verte). Dès que vous le remplacez par vos `EXPECT_…`, il devient actif. Inspirez-vous des tests déjà écrits au-dessus. Les tests déjà écrits de la story commencent par `EN_ATTENTE(...)` : **supprimez cette ligne** pour les activer.

- `ForceBrute.EchecsTropEspaces` : echecs Trop Espaces
- `ForceBrute.LimiteA59Secondes` : limite A59 Secondes
- `ForceBrute.LimiteA60SecondesExclue` : limite A60 Secondes Exclue
- `ForceBrute.DeuxIpMelangeesSousLeSeuil` : deux Ip Melangees Sous Le Seuil
- `ForceBrute.DeuxIpAttaquantes` : deux Ip Attaquantes
- `ForceBrute.LesSuccesNeComptentPas` : les Succes Ne Comptent Pas
- `ForceBrute.JournalDansLeDesordre` : journal Dans Le Desordre
- `ForceBrute.UneSeuleAlerteParIp` : une Seule Alerte Par Ip

```
cmake -S . -B build
cmake --build build --config Release
build\Release\tests_unitaires.exe ForceBrute.
```

### Fonction `detecterForceBruteSimple` (`src/forcebrute.cpp`)

#### Étape 1 : TODO 1

**À faire.** Créer le vecteur d'alertes et un vecteur ipDejaSignalees (std::vector<std::string>).

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe ForceBrute.`.

**Commit.** `feat: detecterForceBruteSimple, TODO 1 (US-03)`

#### Étape 2 : TODO 2

**À faire.** Pour chaque entrée e : passer si ce n'est pas un échec (estEchec) ou si son IP est déjà signalée (contient(ipDejaSignalees, e.ip)).

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe ForceBrute.`.

**Commit.** `feat: detecterForceBruteSimple, TODO 2 (US-03)`

#### Étape 3 : TODO 3

**À faire.** Compter, en reparcourant TOUT le journal, les échecs "autre" de la même IP avec e.horodatage <= autre.horodatage < e.horodatage + fenetre.

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe ForceBrute.`.

**Commit.** `feat: detecterForceBruteSimple, TODO 3 (US-03)`

#### Étape 4 : TODO 4

**À faire.** Si compte >= seuil : ajouter creerAlerte(2, "ForceBrute", e.ip, message, e.horodatage) avec le message  compte + " echecs de connexion en " + fenetre + " s depuis " + ip (std::to_string pour les nombres), puis mémoriser l'IP.

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe ForceBrute.`.

**Commit.** `feat: detecterForceBruteSimple, TODO 4 (US-03)`

**Pièges à éviter.** Fenêtre fermée à droite (`<=`) : le cas 60 s échoue. Compter les `SUCCESS`. Une alerte par échec au lieu d'une par IP.

### Fin de la story

1. Tous les tests `ForceBrute.*` sont verts, zéro avertissement.
2. `git push -u origin feature/us-03-force-brute`, ouvrez la **pull request** (modèle fourni), liez-la à la story.
3. Complétez les diagrammes liés à la story : etat-force-brute-ip, uml-classes.
4. Votre PR est relue par le binôme **B3**.

**Bloqué ?** Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué », fichier `US-03`). Toujours bloqués : levez la main.


## US-11 : Détecter une connexion réussie juste après des échecs (S3)

**But.** Le code de la règle est **fourni** (branche `fourni/US-11-succes-apres-echecs`). Votre travail : l'**intégrer** dans `analyser`, mettre à jour le test d'intégration (3 alertes deviennent 4), et **expliquer** la règle à l'oral.

**Critères d'acceptation.**

- Un succès de la même IP moins de 60 s après la 5e échec : alerte CRITIQUE.
- Un succès plus tard, d'une autre IP, ou après 4 échecs : aucune alerte.
- Une alerte par IP.

**Branche :** `fourni/US-11-succes-apres-echecs` · **Fichiers :** src/compromission.cpp (fourni), src/analyse.cpp · **Tests :** Compromission.*, Integration.FichierExemple (3 alertes deviennent 4)

**Pour commencer.** Le code est **fourni** ; votre travail est de l'**intégrer**, de le **tester** et de l'**expliquer**.

1. `git switch -c feature/us-11-integration`, puis `git merge origin/fourni/US-11-succes-apres-echecs`.
2. Dans `src/analyse.cpp`, ajoutez l'appel à `detecterSuccesApresEchecs(entrees, seuil, fenetre)` avec les trois autres règles, avant le tri.
3. Dans `tests/test_integration.cpp`, passez de 3 à 4 alertes et vérifiez l'ordre (la règle de niveau 3 est triée avant la force brute).
4. Lancez `tests_unitaires.exe Integration.` puis `Compromission.`. Préparez l'explication orale de la règle.

**Pièges à éviter.** Oublier de mettre à jour `Integration.FichierExemple` (3 → 4). Confondre « juste après » (< 60 s après la fin de la rafale) et « dans la fenêtre ».

**Diagrammes :** (diagramme du binôme au choix). Votre PR est relue par **B3**.

**Besoin de comprendre le code fourni ?** Essayez d'abord 15 minutes seuls, puis ouvrez le guide de cette story (étiquette « si bloqué », fichier `US-11`). Toujours bloqués : levez la main.


## US-13 : Observer threads, mutex et sémaphore (S3 bis)

**But.** Le code est **fourni** (branche `fourni/US-13-threads-mutex-semaphore`). Votre travail : l'intégrer, lancer `demo_threads`, **prédire puis observer** (compteur avec et sans mutex, parking à 2 places), exécuter ThreadSanitizer, et expliquer.

**Critères d'acceptation.**

- Même résultat que `analyser` avec 4 threads.
- 4 threads × 50 000 ajouts = 200 000 avec mutex.
- Jamais plus de 2 threads en même temps avec un sémaphore à 2 places.

**Branche :** `fourni/US-13-threads-mutex-semaphore` · **Fichiers :** src/parallele.*, src/compteur.*, src/semaphore.* (fournis), outils/demo_threads.cpp · **Tests :** Parallele.*, Mutex.*, Semaphore.*

**Pour commencer.** Le code est **fourni** ; votre travail est de l'**intégrer**, de le **tester** et de l'**expliquer**.

1. `git merge origin/fourni/US-13-threads-mutex-semaphore` dans une branche `feature/us-13-integration`.
2. Lancez `demo_threads` : **écrivez d'abord votre prédiction**, puis comparez avec le résultat (fiche d'expérience).
3. Lancez `tests_unitaires.exe Mutex.` puis `Semaphore.` puis `Parallele.`.
4. Sous Linux, le job ThreadSanitizer de la CI doit être vert ; lisez sa sortie.

**Pièges à éviter.** Oublier `join()`. Confondre mutex (un seul) et sémaphore (au plus N).

**Diagrammes :** thread-data-race, thread-mutex, thread-semaphore. Votre PR est relue par **B3**.

**Besoin de comprendre le code fourni ?** Essayez d'abord 15 minutes seuls, puis ouvrez le guide de cette story (étiquette « si bloqué », fichier `US-13`). Toujours bloqués : levez la main.

