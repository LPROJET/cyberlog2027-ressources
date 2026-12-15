# Cours : les sockets en C++

*Faire communiquer deux programmes à travers le réseau. BTS CIEL, préparation au mini-projet CyberLog. Durée : environ 25 minutes, avant de découvrir le serveur CyberLog fourni (US-14).*

**Objectif.** Savoir écrire un serveur et un client TCP simples en C++.

## 1. Pourquoi les sockets ?

- **Le web** : le navigateur (client) demande une page à un serveur web, sur le port 80 ou 443.
- **L'administration à distance** : SSH ouvre un terminal sur une autre machine, sur le port 22.
- **La collecte de logs** : dans CyberLog, plusieurs machines envoient leurs journaux à un serveur central.

Point commun : deux programmes qui s'échangent des données à travers le réseau. Messagerie, jeux en ligne et bases de données reposent aussi sur des sockets, même quand une bibliothèque les cache.

## 2. Qu'est-ce qu'un socket ?

Un **socket** est un point de communication : le programme y écrit pour envoyer des données, et y lit pour en recevoir.

- créé par l'appel `socket()` ;
- désigné par un numéro (un descripteur), comme un fichier ouvert ;
- s'utilise avec `send()` et `recv()`, puis se ferme avec `close()`.

*L'image du téléphone.* Il faut un combiné de chaque côté. Le serveur attend les appels, le client compose le numéro. Un socket n'est pas le réseau lui-même : c'est la prise par laquelle le programme y accède.

Sous Windows, le descripteur est de type `SOCKET` et la fermeture se fait avec `closesocket()`.

## 3. Adresse : IP + port

*L'immeuble et l'appartement.*

- **L'adresse IP** identifie la machine. `127.0.0.1` désigne la machine locale, pratique pour tester.
- **Le port** identifie le programme sur cette machine : un nombre de 0 à 65535.

Ports usuels : 22 pour SSH, 80 pour le web, 443 pour le web chiffré. Dans CyberLog, on utilise le port 5000.

## 4. Client et serveur

| Le serveur | Le client |
|---|---|
| Attend les connexions | Prend l'initiative de la connexion |
| Écoute sur un port connu et fixe | Connaît l'IP et le port du serveur |
| Peut servir plusieurs clients | Envoie des requêtes, lit les réponses |

Le serveur est passif : il démarre en premier et attend. Le client est actif : il appelle. Une fois la connexion établie, les deux peuvent envoyer et recevoir.

## 5. TCP ou UDP

| | TCP | UDP |
|---|---|---|
| Image | un appel téléphonique | une carte postale |
| Connexion | oui, on décroche avant de parler | non, on envoie directement |
| Fiabilité | tout arrive, dans l'ordre | des données peuvent se perdre |
| Usages | web, SSH, transfert de logs | visio, jeux en ligne, streaming |
| Type de socket | `SOCK_STREAM` | `SOCK_DGRAM` |

CyberLog utilise TCP : aucune ligne de log ne doit être perdue. Tout le cours se fait en TCP.

## 6. Les étapes du serveur

1. `socket()` : créer le socket, le téléphone.
2. `bind()` : choisir le port, le numéro.
3. `listen()` : se mettre en attente d'appels.
4. `accept()` : attendre un client, puis recevoir un **nouveau socket dédié à ce client**.

`accept()` bloque tant qu'aucun client ne se présente. Le socket d'écoute ne sert qu'à accueillir ; les données s'échangent avec le socket renvoyé par `accept()`.

Côté client, il n'y a que deux étapes de préparation : `socket()` puis `connect()`.

```
Serveur                         Client
socket, bind, listen, accept    socket, connect
        <------ « CYBERLOG pret »
        <------ PING
        ------> PONG
        <------ QUIT
        ------> BYE
close                           close
```

## 7. Exemple : un serveur d'écho

```cpp
int ecoute = socket(AF_INET, SOCK_STREAM, 0);           // 1. créer
sockaddr_in adr{};
adr.sin_family      = AF_INET;
adr.sin_addr.s_addr = htonl(INADDR_ANY);
adr.sin_port        = htons(5000);
bind(ecoute, (sockaddr*)&adr, sizeof(adr));             // 2. le port
listen(ecoute, 5);                                      // 3. écouter
int client = accept(ecoute, nullptr, nullptr);          // 4. attendre
char tampon[256];
int n = recv(client, tampon, sizeof(tampon), 0);
send(client, tampon, n, 0);                             // renvoie l'écho
close(client);
```

Gestion d'erreurs omise pour la lisibilité. En-têtes sous Linux : `sys/socket.h` et `netinet/in.h`.

- `htons` convertit le port au format réseau ;
- `INADDR_ANY` : le serveur accepte les connexions sur toutes les cartes réseau ;
- sous Windows, ajouter `WSAStartup()` au début et utiliser `closesocket()`.

## 8. Le client correspondant

```cpp
int s = socket(AF_INET, SOCK_STREAM, 0);                // 1. créer
sockaddr_in serveur{};
serveur.sin_family = AF_INET;
serveur.sin_port   = htons(5000);
inet_pton(AF_INET, "127.0.0.1", &serveur.sin_addr);
connect(s, (sockaddr*)&serveur, sizeof(serveur));       // 2. se connecter
send(s, "bonjour\n", 8, 0);                             // 3. envoyer
char tampon[256];
int n = recv(s, tampon, sizeof(tampon), 0);             // 4. recevoir
close(s);
```

Le client ne fait ni `bind()` ni `listen()` : le système choisit lui-même son port d'émission. `inet_pton` convertit une adresse écrite en texte, ici `127.0.0.1`, en adresse binaire. Le `\n` final marque la fin du message.

## 9. Se connecter, envoyer, recevoir

| Appel | Rôle |
|---|---|
| `connect()` | composer le numéro du serveur (client) |
| `send()` | envoyer des octets |
| `recv()` | recevoir des octets, en attendant s'il n'y en a pas |
| `close()` | raccrocher |

**Valeur renvoyée par `recv()`** : plus de 0, nombre d'octets reçus ; 0, l'autre côté a raccroché ; moins de 0, erreur. Toujours la tester.

## 10. Piège classique : TCP est un flux d'octets

TCP ressemble à un tuyau d'eau : il garantit l'ordre des octets, pas leurs frontières. Le client envoie `BONJOUR` puis `ALICE` ; le serveur peut recevoir `BONJOURAL` puis `ICE`. Un seul `recv()` peut renvoyer la moitié d'un message ou deux messages collés.

**La règle de CyberLog** : un message est une ligne terminée par `\n`. Le serveur lit les octets jusqu'au retour à la ligne, puis traite la ligne. L'autre solution est d'annoncer la longueur au début du message.

## 11. Servir plusieurs clients

Avec un seul thread, un client lent bloque tous les autres. Solution : le thread principal ne fait que `accept()` en boucle et confie chaque client à un nouveau thread.

- un **thread par client** ;
- un **mutex** pour protéger les données partagées (un compteur `nb_requetes`, l'affichage console) ;
- un **sémaphore** pour limiter le nombre de clients servis en même temps (4 places dans le serveur CyberLog).

Voir le cours « Thread, mutex, sémaphore » pour le détail.

## 12. Erreurs fréquentes

| Symptôme | Cause probable |
|---|---|
| `bind()` échoue | port déjà utilisé : un ancien serveur tourne encore |
| `connect()` échoue | serveur non lancé, ou mauvais port |
| Message coupé ou collé | TCP est un flux : il manque un séparateur |
| `recv()` renvoie 0 | l'autre côté a fermé la connexion |
| Le programme se fige | `accept()` et `recv()` attendent : ils sont bloquants |

Sous Windows, le pare-feu demande l'autorisation au premier lancement d'un serveur : il faut cliquer sur Autoriser.

## 13. À retenir

- **Adresse** : IP + port désignent un programme sur une machine.
- **Serveur** : `socket`, `bind`, `listen`, puis `accept`.
- **Client** : `socket`, `connect`, puis `send` et `recv`.
- **Flux TCP** : un message est une ligne terminée par `\n`.

Prochaine étape : le serveur CyberLog fourni (US-14, séance S4) : vous le lancez, dialoguez avec `client`, lancez `rafale 4 20000` et comparez `serveur` et `serveur_sans_mutex`. Un QCM de révision (sockets, threads, mutex, sémaphores) accompagne ce cours.
