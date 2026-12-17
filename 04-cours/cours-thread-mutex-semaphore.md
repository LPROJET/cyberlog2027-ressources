# Cours – Thread, mutex, sémaphore en C++17

Support de cours du mini-projet Cyber – BTS CIEL

*Compilation : `g++ -std=c++17 -pthread fichier.cpp` ou Visual Studio (C++17, `/std:c++17`).*

## 1. Pourquoi la programmation concurrente ?

Un programme classique fait **une chose à la fois**. Or un ordinateur a plusieurs cœurs, et beaucoup de programmes attendent (réseau, disque, capteur). Pendant qu'une tâche attend, une autre peut avancer.

**Vie réelle – la cuisine d'un restaurant.** Un seul cuisinier qui découpe, cuit, dresse et sert les plats met très longtemps. Avec plusieurs cuisiniers qui travaillent en même temps, le restaurant sert plus de clients. Mais il faut s'organiser : un seul four, un seul plan de travail, un seul carnet de commandes. C'est exactement le problème des threads.

Le gain a un prix : les threads **partagent la mémoire** du programme. Sans règles, ils se gênent et corrompent les données. Les outils de ce cours (mutex, sémaphore) sont ces règles.

## 2. Le thread

### 2.1 Définition

Un **processus** est un programme en cours d'exécution, avec sa propre mémoire. Un **thread** (fil d'exécution) est une suite d'instructions exécutée à l'intérieur d'un processus. Tous les threads d'un processus partagent la même mémoire (variables globales, tas), mais chacun a sa **propre pile** (ses variables locales).

**Vie réelle – le supermarché.** Le supermarché est le processus : un bâtiment, un stock commun. Chaque caissière est un thread : elle travaille à son rythme, avec son propre tiroir-caisse (pile), mais toutes puisent dans le même stock (mémoire partagée).

### 2.2 Premier exemple

```cpp
#include <iostream>
#include <thread>

void saluer(int id) {
    std::cout << "Bonjour du thread " << id << "\n";
}

int main() {
    std::thread t1(saluer, 1);   // démarre immédiatement
    std::thread t2(saluer, 2);
    t1.join();                   // attend la fin de t1
    t2.join();
}
```

- `std::thread t(fonction, arguments...)` crée **et démarre** le thread.
- `join()` bloque le thread appelant jusqu'à la fin du thread.
- **Règle absolue :** chaque thread doit être `join()` ou `detach()` avant sa destruction, sinon le programme s'arrête (`std::terminate`).
- L'ordre d'exécution n'est **pas garanti** : relancez le programme, les messages peuvent être dans un autre ordre, voire mélangés.

### 2.3 Erreurs classiques

- Oublier `join()`.
- Passer une référence : il faut `std::ref(x)`, sinon le thread reçoit une copie.
- Utiliser une variable locale dont le thread a besoin après la fin de la fonction qui l'a créé.
- Croire que le thread démarré en premier finit en premier.

## 3. La race condition (condition de concurrence)

### 3.1 Définition

Il y a **race condition** quand le résultat dépend de l'ordre d'exécution des threads et qu'au moins un thread **modifie** une donnée partagée sans protection.

**Vie réelle – le compte bancaire commun.** Solde : 100 €. Alice et Bob retirent chacun 80 € au distributeur au même instant. Chacun lit « solde = 100 », voit que c'est suffisant, retire 80 €, écrit « solde = 20 ». La banque a donné 160 € alors qu'il n'y en avait que 100. La lecture et l'écriture n'étaient pas **atomiques**.

### 3.2 Pourquoi `++compteur` n'est pas sûr

L'instruction `++compteur` semble unique, mais le processeur fait trois opérations :

1. Lire `compteur` dans un registre.
2. Ajouter 1.
3. Écrire le résultat dans `compteur`.

```text
Thread A : lit 5        |
Thread B :              | lit 5
Thread A : écrit 6      |
Thread B :              | écrit 6     <- un incrément est perdu !
```

Le fichier `demo_race.cpp` du projet le montre : avec 4 threads et 100 000 incréments chacun, on attend 400 000 et on obtient un nombre bien plus petit, différent à chaque exécution.

### 3.3 Section critique

La **section critique** est la portion de code qui accède à la donnée partagée. Une seule thread à la fois doit s'y trouver : c'est l'**exclusion mutuelle**. Le mutex est l'outil qui la garantit.

## 4. Le mutex (exclusion mutuelle)

### 4.1 Définition

Un **mutex** (*mutual exclusion*) est un verrou. Un thread le **prend** (`lock`) avant d'entrer dans la section critique et le **rend** (`unlock`) en sortant. Si le mutex est déjà pris, les autres threads **attendent**.

**Vie réelle – les toilettes d'un café.** Il y a une seule clé, accrochée au comptoir. Celui qui veut entrer prend la clé ; les suivants font la queue. En sortant, il rapporte la clé et le suivant peut y aller. Jamais deux personnes en même temps. Un mutex a toujours **un propriétaire** : celui qui a pris la clé doit la rendre.

### 4.2 Utilisation correcte : `std::lock_guard`

```cpp
#include <mutex>
#include <thread>
#include <vector>
#include <iostream>

long compteur = 0;
std::mutex m;

void incrementer() {
    for (int i = 0; i < 100000; ++i) {
        std::lock_guard<std::mutex> lock(m);   // prend le verrou
        ++compteur;                             // section critique
    }                                           // lock détruit -> verrou rendu
}

int main() {
    std::vector<std::thread> ts;
    for (int i = 0; i < 4; ++i) ts.emplace_back(incrementer);
    for (auto& t : ts) t.join();
    std::cout << compteur << "\n";   // toujours 400000
}
```

`lock_guard` applique le principe **RAII** : le verrou est pris à la construction et rendu automatiquement à la destruction, même si une exception est levée ou si on fait un `return` en plein milieu. N'appelez jamais `m.lock()` / `m.unlock()` à la main : un oubli de `unlock` bloque tout le programme.

### 4.3 Les trois types de verrous à connaître

| Outil | Usage |
| --- | --- |
| `std::lock_guard` | Cas simple : verrou pris au début du bloc, rendu à la fin. |
| `std::unique_lock` | Verrou que l'on peut rendre et reprendre ; **obligatoire** avec `condition_variable`. |
| `std::scoped_lock` (C++17) | Prend **plusieurs** mutex d'un coup sans risque de deadlock. |

### 4.4 Règles d'or

1. **Section critique courte.** Protégez seulement l'accès à la donnée, pas un calcul de 2 secondes.
2. **Un mutex par donnée** (ou groupe de données liées) et on documente lequel protège quoi.
3. **Jamais de `sleep` ni d'entrée/sortie lente** sous verrou si on peut l'éviter.
4. **Toujours RAII.**
5. Un mutex protège une **donnée**, pas un morceau de code : tous les accès à cette donnée doivent prendre le même mutex (lecture comprise).

## 5. Le deadlock (interblocage)

### 5.1 Définition

Un **deadlock** survient quand deux threads (ou plus) s'attendent mutuellement pour toujours.

**Vie réelle – le carrefour bloqué.** Quatre voitures arrivent en même temps à un carrefour sans priorité, chacune s'engage et attend que celle de droite avance. Personne ne peut avancer, personne ne recule : tout est bloqué.

**Vie réelle – le déjeuner des deux cuisiniers.** Il y a un couteau et une planche. Le cuisinier A prend le couteau puis veut la planche. Le cuisinier B prend la planche puis veut le couteau. Chacun tient une ressource et attend l'autre.

```cpp
// Thread A                  // Thread B
m1.lock();                   m2.lock();
m2.lock();   // attend B     m1.lock();   // attend A  -> DEADLOCK
```

### 5.2 Les quatre conditions (Coffman)

Le deadlock n'est possible que si les quatre conditions sont réunies : exclusion mutuelle, détention et attente (on garde une ressource en en demandant une autre), pas de réquisition (on ne peut pas arracher un verrou), attente circulaire. **Supprimer une seule condition suffit.**

### 5.3 Solutions

- **Ordre global :** tous les threads prennent les mutex dans le même ordre (toujours m1 puis m2).
- **`std::scoped_lock(m1, m2)`** (C++17) : prend les deux de manière atomique.
- **Réduire** le nombre de verrous détenus en même temps.

```cpp
std::scoped_lock lock(m1, m2);   // pas de deadlock, quel que soit l'ordre des threads
```

La démo `demo_deadlock bad` utilise des `timed_mutex` pour **détecter** le blocage au lieu de rester figé ; `demo_deadlock good` montre la correction.

## 6. La condition\_variable (salle d'attente)

Avant le sémaphore, il faut comprendre l'outil qui permet d'**attendre sans consommer de processeur**.

**Vie réelle – le cabinet médical.** Le patient n'ouvre pas la porte du médecin toutes les 10 secondes pour vérifier s'il est libre (attente active : on gâche de l'énergie et on dérange). Il s'assoit en salle d'attente et la secrétaire l'appelle quand c'est son tour (attente passive, réveil sur événement).

```cpp
std::mutex m;
std::condition_variable cv;
bool pret = false;

// thread qui attend
std::unique_lock<std::mutex> lock(m);
cv.wait(lock, [] { return pret; });   // dort jusqu'à notification ET pret == true

// thread qui signale
{ std::lock_guard<std::mutex> lock(m); pret = true; }
cv.notify_one();
```

Points essentiels :

- `wait` **rend le mutex** pendant qu'il dort, puis le **reprend** au réveil.
- Le prédicat (la lambda) protège contre les **réveils parasites** (*spurious wakeups*) : on revalide toujours la condition.
- On modifie la condition sous mutex, puis on notifie.

## 7. Le sémaphore

### 7.1 Définition

Un **sémaphore** est un **compteur de ressources disponibles** avec deux opérations atomiques :

- `acquire()` (historiquement **P**) : si le compteur est > 0, le décrémenter et continuer ; sinon **attendre**.
- `release()` (historiquement **V**) : incrémenter le compteur et réveiller un thread en attente.

**Vie réelle – le parking.** Un parking de 3 places est un sémaphore initialisé à 3. Une voiture qui entre fait `acquire` (places : 2). Quand le compteur arrive à 0, la barrière reste fermée : les voitures attendent. Une voiture qui sort fait `release` (places : 1) et la barrière s'ouvre pour la première voiture en attente.

### 7.2 Mutex ou sémaphore ?

|  | Mutex | Sémaphore |
| --- | --- | --- |
| Valeur | Verrouillé / libre (0 ou 1) | Compteur 0..N |
| Utilité | **Exclusion mutuelle** : un seul à la fois | **Comptage de ressources** et **signalement** entre threads |
| Propriétaire | Oui : celui qui verrouille déverrouille | Non : un thread peut `acquire`, un autre `release` |
| Exemple réel | La clé des toilettes | Les places d'un parking |

Un mutex, c'est donc un sémaphore à une seule place, mais avec en plus la notion de propriétaire.

### 7.3 Implémentation en C++17

`std::counting_semaphore` n'existe qu'en C++20. En C++17, on le construit avec un mutex, une `condition_variable` et un compteur :

```cpp
class Semaphore {
public:
    explicit Semaphore(int initial = 0) : count_(initial) {}

    void acquire() {
        std::unique_lock<std::mutex> lock(m_);
        cv_.wait(lock, [this] { return count_ > 0; });   // attend une place
        --count_;                                         // la prend
    }

    void release() {
        {
            std::lock_guard<std::mutex> lock(m_);
            ++count_;                                     // rend une place
        }
        cv_.notify_one();                                 // réveille un en attente
    }

private:
    std::mutex m_;
    std::condition_variable cv_;
    int count_;
};
```

Remarquez le rôle de chaque pièce : le **mutex** protège le compteur, la **condition\_variable** endort et réveille, le **compteur** mémorise le nombre de places.

## 8. Le problème producteur / consommateur

**Vie réelle – le passe-plat d'un restaurant.** Les cuisiniers (producteurs) posent les plats prêts sur le passe-plat. Les serveurs (consommateurs) les prennent. Le passe-plat a **N emplacements** :

- S'il est plein, le cuisinier doit attendre qu'un serveur libère une place.
- S'il est vide, le serveur doit attendre qu'un plat arrive.
- Deux serveurs ne doivent pas attraper **le même plat** en même temps.

On utilise donc **trois outils** :

| Outil | Valeur initiale | Rôle |
| --- | --- | --- |
| `freeSlots` (sémaphore) | N | Compte les emplacements libres, bloque les producteurs si plein |
| `usedSlots` (sémaphore) | 0 | Compte les plats prêts, bloque les consommateurs si vide |
| `mutex` | — | Protège les index et le tableau (deux threads ne modifient pas la file en même temps) |

```cpp
void push(const T& item) {
    freeSlots_.acquire();                      // 1. attendre une place libre
    { std::lock_guard<std::mutex> lock(m_);    // 2. section critique courte
      data_[tail_] = item;
      tail_ = (tail_ + 1) % data_.size(); }
    usedSlots_.release();                      // 3. signaler un plat prêt
}
```

**Pourquoi cet ordre ?** On attend le sémaphore **avant** de prendre le mutex. Si on prenait le mutex d'abord puis qu'on attende une place libre, le producteur dormirait en gardant le mutex : aucun consommateur ne pourrait le prendre pour libérer une place. C'est un **deadlock**.

### 8.1 L'arrêt propre : la pilule empoisonnée

Un consommateur attend indéfiniment s'il n'y a plus de producteur. Solution : quand tous les producteurs ont fini, on pousse dans le buffer un événement spécial `Stop` par consommateur. Chaque consommateur qui reçoit `Stop` se termine. Dans la vie réelle : le chef de cuisine pose sur le passe-plat un panneau « service terminé » pour chaque serveur.

## 9. Mesurer la performance

```cpp
auto t0 = std::chrono::steady_clock::now();
// ... travail ...
auto ms = std::chrono::duration_cast<std::chrono::milliseconds>(
              std::chrono::steady_clock::now() - t0).count();
```

Résultats de référence obtenus avec un programme de démonstration (3 producteurs, 300 événements chacun, 200 µs de traitement par événement ; vos mesures varieront selon la machine) :

| Consommateurs | Durée (ordre de grandeur) |
| --- | --- |
| 1 | environ 250 ms |
| 4 | environ 65 ms |

L'accélération n'est jamais parfaitement linéaire : le mutex, les sémaphores et le nombre de cœurs la limitent (loi d'Amdahl). Vos mesures dépendront de votre machine : mesurez plusieurs fois et prenez la médiane.

## 10. Tableau de synthèse

| Notion | Problème résolu | Analogie | Outil C++17 |
| --- | --- | --- | --- |
| Thread | Faire plusieurs choses en même temps | Caissières d'un supermarché | `std::thread`, `join()` |
| Race condition | (c'est le problème) | Retrait simultané sur un compte commun | — |
| Mutex | Un seul thread à la fois sur une donnée | Clé des toilettes | `std::mutex`, `lock_guard` |
| Deadlock | (c'est le problème) | Carrefour bloqué | `scoped_lock`, ordre global |
| Condition variable | Attendre sans consommer le CPU | Salle d'attente | `condition_variable` |
| Sémaphore | Compter des ressources, signaler | Places d'un parking | Classe `Semaphore` (mutex + cv) |

## 11. Questions de vérification

1. Quelle est la différence entre un processus et un thread ?
2. Pourquoi `++compteur` n'est-il pas sûr entre plusieurs threads ?
3. Que se passe-t-il si on oublie `join()` ?
4. Quel avantage `lock_guard` a-t-il sur `lock()`/`unlock()` ?
5. Donnez un exemple de deadlock de la vie réelle et la méthode pour l'éviter.
6. Pourquoi `wait` utilise-t-il un prédicat ?
7. Mutex ou sémaphore : lequel utiliser pour limiter à 5 le nombre de connexions simultanées à un serveur ? Pourquoi ?
8. Dans `push()`, que se passerait-il si on prenait le mutex avant `freeSlots_.acquire()` ?
9. À quoi sert l'événement `Stop` dans un programme producteurs/consommateurs ?
10. Pourquoi 4 consommateurs ne sont-ils pas exactement 4 fois plus rapides qu'un seul ?
