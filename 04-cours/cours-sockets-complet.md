**Les sockets et la communication réseau**

Cours général, niveau BTS CIEL : sans programmation

# Présentation du cours

Ce cours explique **comment deux programmes situés sur des machines différentes se parlent à travers un réseau**. L'outil qui rend cela possible s'appelle le **socket** (prononcer « sokète », de l'anglais « prise »). Les sockets sont à la base du web, de la messagerie, des jeux en ligne, des objets connectés et de presque tout ce qui communique sur Internet.

Le cours est **indépendant de tout langage de programmation** : on y comprend les idées, les schémas et le vocabulaire. Ce sont les mêmes quel que soit le langage utilisé ensuite (C, C++, Python, Java, C#, JavaScript…).

### Objectifs

- expliquer ce qu'est un socket et à quoi il sert ;

- situer les sockets dans les modèles en couches (TCP/IP, OSI) ;

- distinguer TCP et UDP et choisir le bon selon le besoin ;

- décrire le cycle de vie d'un socket côté serveur et côté client ;

- comprendre comment les données circulent (flux d'octets, messages, protocoles) ;

- connaître les grandes façons de servir plusieurs clients à la fois ;

- reconnaître les erreurs réseau courantes et les risques de sécurité ;

- utiliser les outils d'observation (ping, netstat, Wireshark…).

### Prérequis

- notion de programme et de processus ;

- savoir ce qu'est une adresse IP (rappelée au chapitre 2).

### Plan du cours

| **Partie**                  | **Chapitres**                                                              | **Question centrale**                                         |
|-----------------------------|----------------------------------------------------------------------------|---------------------------------------------------------------|
| A. Les bases réseau         | 1\. Communiquer entre machines ; 2. Rappels de réseau                      | Comment des machines s'organisent-elles pour se parler ?      |
| B. Le concept de socket     | 3\. Qu'est-ce qu'un socket ? 4. Les types de sockets                       | Quel est l'outil qui connecte un programme au réseau ?        |
| C. Fonctionnement détaillé  | 5\. TCP 6. UDP 7. Cycle de vie 8. Les données sur le réseau                | Que se passe-t-il exactement pendant une communication ?      |
| D. Servir plusieurs clients | 9\. Modèles de serveurs 10. Bloquant ou non bloquant                       | Comment un serveur répond-il à des centaines de clients ?     |
| E. Aller plus loin          | 11\. Robustesse et erreurs 12. Sécurité 13. Les sockets dans le monde réel | Comment rendre une communication fiable, sûre et observable ? |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Conventions de ce document</strong></p>
<p>Les encadrés <strong>verts</strong> donnent des exemples de la vie courante, les <strong>jaunes</strong> résument l'essentiel à retenir, les <strong>orange</strong> signalent un piège, les <strong>bleus</strong> apportent un complément.</p>
<p>Les termes techniques apparaissent en <strong>gras</strong> à leur première définition et sont repris dans le <strong>glossaire</strong> en fin de document.</p></td>
</tr>
</tbody>
</table>

# Partie A : Les bases réseau

## Chapitre 1. Communiquer entre machines

### 1.1 Processus et communication

Un **programme** est un fichier qui contient des instructions. Quand on le lance, le système crée un **processus** : un programme en train de s'exécuter, avec sa propre mémoire. Chaque processus vit dans sa bulle : il ne peut pas lire directement la mémoire d'un autre. Pour échanger des informations, deux processus doivent donc **communiquer** par un canal prévu pour cela.

<img src="cours-sockets-complet-media/media/ec13b7a980b6dbeb80c9c993201819758129e7cf.png" title="Figure 1.1 : communication locale et communication distante" style="width:5.83333in;height:3.4375in" alt="Figure 1.1 : communication locale et communication distante" />

*Figure 1.1 : communication locale et communication distante*

|                         | **Communication locale**                                | **Communication distante**                         |
|-------------------------|---------------------------------------------------------|----------------------------------------------------|
| Où sont les processus ? | Sur la même machine                                     | Sur des machines différentes                       |
| Moyens                  | Fichier partagé, tube, mémoire partagée, socket local   | Réseau (câble, Wi-Fi, fibre, 4G/5G)                |
| Contraintes             | Rapide et fiable                                        | Plus lent, des pertes et des pannes sont possibles |
| Exemple                 | Un traitement de texte et son correcteur orthographique | Le navigateur et un site web                       |

Le **socket** a la particularité de fonctionner dans les deux cas : le programme l'utilise de la même manière, que l'autre processus soit sur la même machine ou à l'autre bout du monde.

### 1.2 Deux grands modèles : client-serveur et pair à pair

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><img src="cours-sockets-complet-media/media/7690d35a8808ae7ad5c610f68ec19c79caea5754.png" title="Figure 1.2 : client-serveur" style="width:2.91667in;height:1.45833in" alt="Figure 1.2 : client-serveur" /></p>
<p><em>Figure 1.2 : client-serveur</em></p></td>
<td><p><img src="cours-sockets-complet-media/media/954af644db25acdc2278d7e897d577b9ac29ccd2.png" title="Figure 1.3 : pair à pair" style="width:1.46875in;height:2.91667in" alt="Figure 1.3 : pair à pair" /></p>
<p><em>Figure 1.3 : pair à pair</em></p></td>
</tr>
</tbody>
</table>

Dans le modèle **client-serveur**, les rôles sont séparés : le **serveur** attend et répond, les **clients** prennent l'initiative et demandent. Dans le modèle **pair à pair** (peer-to-peer, P2P), chaque machine joue les deux rôles.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Exemple de la vie courante : le restaurant</strong></p>
<p>Le <strong>serveur</strong> (le programme) est le restaurant : il est ouvert à une adresse précise et attend des clients. Les <strong>clients</strong> arrivent, passent commande, reçoivent leur plat, puis repartent. Le restaurant ne vient jamais chercher les clients chez eux.</p>
<p>En pair à pair, ce serait un repas où chaque invité cuisine pour les autres et se sert chez les autres : le BitTorrent et certains appels vidéo fonctionnent ainsi.</p></td>
</tr>
</tbody>
</table>

| **Ce que je fais**            | **Le client**                  | **Le serveur**                        |
|-------------------------------|--------------------------------|---------------------------------------|
| Consulter un site web         | Mon navigateur                 | Le serveur web du site                |
| Envoyer un courriel           | Mon application de messagerie  | Le serveur de messagerie              |
| Jouer en ligne                | Le jeu installé sur ma machine | Le serveur de la partie               |
| Allumer une ampoule connectée | L'application du téléphone     | Le boîtier ou le service de l'ampoule |
| Trouver l'adresse d'un site   | Mon ordinateur                 | Le serveur DNS                        |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Attention</strong></p>
<p>« Client » et « serveur » désignent des <strong>rôles tenus par des programmes</strong>, pas des types de machines. Un même ordinateur peut faire tourner un serveur et plusieurs clients en même temps.</p></td>
</tr>
</tbody>
</table>

### 1.3 Le protocole : les règles de la conversation

Pour se comprendre, deux programmes doivent suivre les mêmes règles : qui parle en premier ? dans quel format ? que répondre si quelque chose ne va pas ? Cet ensemble de règles s'appelle un **protocole**.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Exemple de la vie courante : le coup de téléphone</strong></p>
<p>Au téléphone, on dit « Allô ? », l'autre répond « Oui, bonjour », on explique pourquoi on appelle, puis on termine par « Au revoir ». Personne ne l'a écrit, mais tout le monde suit le même protocole. Si l'un parle français et l'autre japonais, la communication échoue, même si la ligne est parfaite.</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>À retenir</strong></p>
<p>Un <strong>processus</strong> est un programme en cours d'exécution ; deux processus communiquent par un canal.</p>
<p>Le <strong>client</strong> prend l'initiative, le <strong>serveur</strong> attend et répond.</p>
<p>Un <strong>protocole</strong> fixe les règles de l'échange. Le socket transporte les messages ; le protocole dit comment les écrire.</p></td>
</tr>
</tbody>
</table>

## Chapitre 2. Rappels de réseau

### 2.1 Pourquoi des couches ?

Envoyer un message d'un ordinateur à un autre est un problème complexe : il faut transformer les données en signaux électriques ou lumineux, trouver le chemin, gérer les pertes, identifier le bon programme à l'arrivée… On le découpe donc en **couches**. Chaque couche s'occupe d'une tâche précise et rend service à la couche du dessus, sans se soucier du reste.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Exemple de la vie courante : envoyer un colis</strong></p>
<p>Vous emballez un cadeau (votre travail), la poste le trie et le route (son travail), les camions le transportent (leur travail). Vous ne savez pas quelle route prend le camion, et le chauffeur ne sait pas ce qu'il y a dans le colis. Chacun fait sa part.</p></td>
</tr>
</tbody>
</table>

### 2.2 Les modèles OSI et TCP/IP

Le modèle théorique **OSI** compte sept couches. Le modèle **TCP/IP**, celui d'Internet, en compte quatre. Voici comment elles se correspondent.

| **OSI (7 couches)** | **TCP/IP (4 couches)** | **Rôle**                                    | **Exemples**         |
|---------------------|------------------------|---------------------------------------------|----------------------|
| 7\. Application     | Application            | Les services utilisés par les programmes    | HTTP, SMTP, DNS, SSH |
| 6\. Présentation    | Application            | Format et chiffrement des données           | TLS, UTF-8, JSON     |
| 5\. Session         | Application            | Ouverture et suivi des dialogues            | Sessions web         |
| 4\. Transport       | Transport              | Dialogue de programme à programme (ports)   | TCP, UDP             |
| 3\. Réseau          | Internet               | Adressage et routage de machine à machine   | IP, ICMP             |
| 2\. Liaison         | Accès réseau           | Transmission entre deux équipements voisins | Ethernet, Wi-Fi      |
| 1\. Physique        | Accès réseau           | Câbles, ondes, signaux                      | Cuivre, fibre, radio |

<img src="cours-sockets-complet-media/media/91d1adc007687ad7de3084a103f454c80ab2d530.png" title="Figure 2.1 : les quatre couches du modèle TCP/IP" style="width:1.60417in;height:3.75in" alt="Figure 2.1 : les quatre couches du modèle TCP/IP" />

*Figure 2.1 : les quatre couches du modèle TCP/IP*

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Où se trouve le socket ?</strong></p>
<p>Le socket se place <strong>entre la couche application et la couche transport</strong>. C'est la porte d'entrée que le programme utilise pour demander à la couche transport (TCP ou UDP) d'envoyer ou de recevoir des données. Nous y revenons au chapitre 3.</p></td>
</tr>
</tbody>
</table>

### 2.3 L'encapsulation

Quand un message descend les couches, chaque couche **ajoute sa propre enveloppe** : c'est l'encapsulation. À l'arrivée, chaque couche retire son enveloppe (décapsulation) et passe le contenu à la couche supérieure.

<img src="cours-sockets-complet-media/media/a765c77fdffa539be198e757a030a5f599b9f028.png" title="Figure 2.2 : l&#39;encapsulation d&#39;un message" style="width:2.09375in;height:4.89583in" alt="Figure 2.2 : l&#39;encapsulation d&#39;un message" />

*Figure 2.2 : l'encapsulation d'un message*

| **Couche**   | **Nom de l'unité de données**     | **Ce que l'en-tête contient**                      |
|--------------|-----------------------------------|----------------------------------------------------|
| Application  | Message                           | Dépend du protocole (ex. la ligne de requête HTTP) |
| Transport    | Segment (TCP) ou datagramme (UDP) | Ports source et destination, numéros de suivi      |
| Internet     | Paquet                            | Adresses IP source et destination, durée de vie    |
| Accès réseau | Trame                             | Adresses MAC source et destination                 |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Exemple de la vie courante : la lettre dans l'enveloppe</strong></p>
<p>Une lettre (le message) est glissée dans une enveloppe qui porte le numéro de l'appartement (le port), elle-même placée dans un sac postal qui porte l'adresse de l'immeuble (l'adresse IP), lui-même chargé dans un camion avec son propre bordereau (la trame).</p></td>
</tr>
</tbody>
</table>

### 2.4 Les adresses

### L'adresse MAC

Chaque carte réseau possède une **adresse MAC** (48 bits, écrite par exemple A4:5E:60:C2:19:7B) fixée à la fabrication. Elle ne sert qu'**entre deux équipements voisins** sur le même réseau local.

### L'adresse IP

L'**adresse IP** identifie une machine sur le réseau, à l'échelle d'Internet. Il en existe deux versions.

|                   | **IPv4**                            | **IPv6**                             |
|-------------------|-------------------------------------|--------------------------------------|
| Taille            | 32 bits (4 octets)                  | 128 bits (16 octets)                 |
| Écriture          | 4 nombres de 0 à 255 : 192.168.1.10 | 8 groupes hexadécimaux : 2001:db8::1 |
| Nombre d'adresses | Environ 4,3 milliards (épuisées)    | Un nombre pratiquement illimité      |
| Usage             | Encore très répandu                 | Se généralise progressivement        |

| **Type d'adresse IPv4** | **Plages**                                                                              | **Utilisation**                                                 |
|-------------------------|-----------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| Privée                  | 10.0.0.0 à 10.255.255.255 ; 172.16.0.0 à 172.31.255.255 ; 192.168.0.0 à 192.168.255.255 | Réseaux internes (maison, entreprise), non routées sur Internet |
| Boucle locale           | 127.0.0.1 (nom : localhost)                                                             | Une machine qui se parle à elle-même : idéal pour tester        |
| Publique                | Toutes les autres                                                                       | Visibles sur Internet                                           |

### Le masque de sous-réseau

Le **masque** indique quelle partie de l'adresse désigne le **réseau** et quelle partie désigne la **machine**. Exemple : 192.168.1.10 avec le masque 255.255.255.0 (noté aussi /24) signifie que 192.168.1 est le réseau et 10 est la machine. Deux machines qui partagent le même début d'adresse sont sur le même réseau local et se parlent directement ; sinon, le message passe par une **passerelle** (le routeur, la box).

### 2.5 Les ports

Une machine fait tourner de nombreux programmes réseau en même temps. L'adresse IP désigne la machine, mais **comment savoir à quel programme est destiné un message ?** C'est le rôle du **numéro de port**, un entier de 0 à 65 535 : l'IP est l'adresse de l'immeuble, le port est le numéro de l'appartement.

<img src="cours-sockets-complet-media/media/4a3c454dc8849415848aed92284a59e189fcd782.png" title="Figure 2.3 : une machine, plusieurs services, un port par service" style="width:5.41667in;height:2.36458in" alt="Figure 2.3 : une machine, plusieurs services, un port par service" />

*Figure 2.3 : une machine, plusieurs services, un port par service*

| **Plage**     | **Nom**                          | **Usage**                                                                           |
|---------------|----------------------------------|-------------------------------------------------------------------------------------|
| 0 à 1023      | Ports réservés (« bien connus ») | Services standards. Il faut des droits d'administrateur pour s'y mettre à l'écoute. |
| 1024 à 49151  | Ports enregistrés                | Applications connues (bases de données, etc.)                                       |
| 49152 à 65535 | Ports dynamiques (éphémères)     | Attribués automatiquement aux clients pour la durée d'une connexion                 |

| **Port** | **Service**                  | **Port** | **Service**               |
|----------|------------------------------|----------|---------------------------|
| 22       | SSH (accès distant sécurisé) | 110      | POP3 (courrier)           |
| 25       | SMTP (envoi de courrier)     | 143      | IMAP (courrier)           |
| 53       | DNS (noms de domaine)        | 443      | HTTPS (web sécurisé)      |
| 80       | HTTP (web)                   | 3306     | MySQL / MariaDB           |
| 21       | FTP (transfert de fichiers)  | 3389     | Bureau à distance Windows |

### 2.6 Le DNS : retrouver une adresse à partir d'un nom

Les humains retiennent des noms (www.exemple.fr), les machines utilisent des adresses IP. Le **DNS** (Domain Name System) est l'annuaire d'Internet : on lui demande l'adresse correspondant à un nom. Cette étape, appelée **résolution de nom**, précède presque toujours l'ouverture d'une connexion.

<img src="cours-sockets-complet-media/media/c6a6ac69791e06cd1cba0ff70ae1ea9a52fe0455.png" title="Figure 2.4 : résolution de nom puis connexion" style="width:4.58333in;height:2.03125in" alt="Figure 2.4 : résolution de nom puis connexion" />

*Figure 2.4 : résolution de nom puis connexion*

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>À retenir</strong></p>
<p>Les réseaux sont organisés en <strong>couches</strong> ; chaque couche ajoute son en-tête (<strong>encapsulation</strong>).</p>
<p><strong>IP</strong> identifie la machine, le <strong>port</strong> identifie le programme sur cette machine.</p>
<p>Un <strong>nom de domaine</strong> est converti en adresse IP par le <strong>DNS</strong>.</p>
<p>127.0.0.1 (localhost) désigne toujours la machine elle-même.</p></td>
</tr>
</tbody>
</table>

# Partie B : Le concept de socket

## Chapitre 3. Qu'est-ce qu'un socket ?

### 3.1 Définition

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Définition</strong></p>
<p>Un <strong>socket</strong> est un <strong>point de terminaison de communication</strong> : une « prise » logicielle par laquelle un programme envoie et reçoit des données à travers un réseau. Il est identifié par une <strong>adresse IP</strong> et un <strong>numéro de port</strong>.</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Exemple de la vie courante : le téléphone</strong></p>
<p>Pour téléphoner, il faut un <strong>combiné</strong> (le socket), un <strong>numéro</strong> (adresse IP + port) et quelqu'un qui décroche à l'autre bout. On compose, la ligne s'ouvre, on parle, on raccroche. Le combiné ne sait pas comment les signaux voyagent : c'est l'affaire de l'opérateur (le réseau).</p></td>
</tr>
</tbody>
</table>

### 3.2 Ce que le programmeur voit

Pour le programme, un socket ressemble beaucoup à un **fichier** : on l'ouvre, on y écrit pour envoyer, on y lit pour recevoir, puis on le ferme. Le système d'exploitation lui attribue un numéro (un **descripteur**) qui sert ensuite de référence. Sous Unix/Linux, « tout est fichier », et les sockets n'y font pas exception.

<img src="cours-sockets-complet-media/media/45639dbff30e13245ffc3c48d5191d77cdd39596.png" title="Figure 3.1 : le socket, interface entre l&#39;application et la pile réseau" style="width:1.76042in;height:3.125in" alt="Figure 3.1 : le socket, interface entre l&#39;application et la pile réseau" />

*Figure 3.1 : le socket, interface entre l'application et la pile réseau*

### 3.3 Adresse de socket et identification d'une connexion

Une **adresse de socket** associe une adresse IP et un port, notée IP:port, par exemple 192.168.1.10:5000. Une connexion TCP est identifiée de façon unique par **quatre valeurs** : IP source, port source, IP destination, port destination.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Exemple concret : deux onglets, un même site</strong></p>
<p>Vous ouvrez deux onglets vers le même site sécurisé (port 443). Le serveur reçoit deux connexions qui se distinguent uniquement par le <strong>port source</strong>, choisi automatiquement par votre machine.</p></td>
</tr>
</tbody>
</table>

| **Connexion**         | **IP source** | **Port source** | **IP destination** | **Port destination** |
|-----------------------|---------------|-----------------|--------------------|----------------------|
| Onglet 1              | 192.168.1.20  | 52 314          | 93.184.216.34      | 443                  |
| Onglet 2              | 192.168.1.20  | 52 315          | 93.184.216.34      | 443                  |
| Autre PC de la maison | 192.168.1.21  | 40 872          | 93.184.216.34      | 443                  |

### 3.4 Un peu d'histoire

- **1983** : l'interface de sockets apparaît dans le système BSD (université de Berkeley, Californie). On parle encore de « sockets de Berkeley ».

- **1992** : Winsock apporte la même interface à Windows.

- Aujourd'hui, tous les systèmes et tous les langages proposent des sockets construits sur ce même modèle. Apprendre le concept une fois, c'est le retrouver partout.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>À retenir</strong></p>
<p>Un socket est une <strong>prise logicielle</strong> qui connecte un programme au réseau.</p>
<p>Il est désigné par <strong>IP + port</strong> ; une connexion TCP par le quadruplet (IP source, port source, IP destination, port destination).</p>
<p>Le système le représente par un <strong>descripteur</strong>, comme un fichier ouvert.</p></td>
</tr>
</tbody>
</table>

## Chapitre 4. Les types de sockets

Selon ce qu'on veut faire, on choisit un type de socket. Les deux plus importants sont les sockets **en mode flux** (TCP) et **en mode datagramme** (UDP).

| **Type**             | **Protocole**              | **Principe**                                           | **Usage typique**                          |
|----------------------|----------------------------|--------------------------------------------------------|--------------------------------------------|
| Flux (stream)        | TCP                        | Connexion établie, flux d'octets fiable et ordonné     | Web, courriel, fichiers, bases de données  |
| Datagramme           | UDP                        | Messages isolés, sans connexion, sans garantie         | DNS, voix, vidéo en direct, jeux           |
| Brut (raw)           | IP, ICMP…                  | Accès direct aux paquets, droits administrateur requis | ping, outils d'analyse et de diagnostic    |
| Local (domaine Unix) | Aucun (interne au système) | Communication entre processus de la même machine       | Services système, bases de données locales |

### 4.1 Deux manières de communiquer

|               | **TCP : le téléphone**                       | **UDP : la carte postale**                  |
|---------------|----------------------------------------------|---------------------------------------------|
| Établissement | On compose et on attend que l'autre décroche | On écrit et on poste, sans prévenir         |
| Fiabilité     | On se fait répéter si on n'a pas entendu     | Si la carte se perd, personne ne le sait    |
| Ordre         | Les phrases arrivent dans l'ordre            | Les cartes peuvent arriver dans le désordre |
| Vitesse       | Plus lent (échanges de vérification)         | Très rapide, peu de contrôle                |
| Destinataires | Un seul interlocuteur                        | Possible vers plusieurs (diffusion)         |

### 4.2 Comment choisir ?

| **Besoin**                                        | **Choix**  | **Pourquoi**                                            |
|---------------------------------------------------|------------|---------------------------------------------------------|
| Charger une page web, envoyer un courriel         | TCP        | Aucune donnée ne doit manquer                           |
| Transférer un fichier, une sauvegarde             | TCP        | Le fichier doit arriver complet et intact               |
| Appel vidéo, voix sur IP                          | UDP        | Mieux vaut perdre quelques images que prendre du retard |
| Jeu en ligne rapide (position des joueurs)        | UDP        | Une information périmée ne sert plus, la vitesse prime  |
| Interroger le DNS (une question, une réponse)     | UDP        | Échange court, peu de coût                              |
| Mesures d'un capteur envoyées toutes les secondes | UDP ou TCP | UDP si une mesure perdue n'est pas grave, TCP sinon     |
| Commande envoyée à un équipement industriel       | TCP        | Une commande perdue n'est pas acceptable                |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>À retenir</strong></p>
<p><strong>TCP</strong> = fiable, ordonné, avec connexion (comme un téléphone).</p>
<p><strong>UDP</strong> = rapide, sans garantie, sans connexion (comme une carte postale).</p>
<p>Le choix dépend de la question : « Vaut-il mieux perdre des données ou perdre du temps ? »</p></td>
</tr>
</tbody>
</table>

# Partie C : Le fonctionnement en détail

## Chapitre 5. TCP : la communication fiable

**TCP** (Transmission Control Protocol) fournit à l'application un canal de communication **fiable, ordonné et bidirectionnel**. Il masque les imperfections du réseau : les paquets perdus sont renvoyés, remis dans l'ordre, et les doublons sont éliminés.

### 5.1 Établir la connexion : la poignée de main en trois temps

Avant d'échanger des données, le client et le serveur s'accordent en trois messages. Ils s'assurent que l'autre est bien présent et choisissent un point de départ pour numéroter les octets.

<img src="cours-sockets-complet-media/media/ad6e4bb16e8947eb87ddf7746f9e651691408330.png" title="Figure 5.1 : l&#39;établissement d&#39;une connexion TCP (three-way handshake)" style="width:5.83333in;height:2.76042in" alt="Figure 5.1 : l&#39;établissement d&#39;une connexion TCP (three-way handshake)" />

*Figure 5.1 : l'établissement d'une connexion TCP (three-way handshake)*

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Exemple de la vie courante : l'appel téléphonique</strong></p>
<p>— « Allô, c'est Anna ? » (SYN) — « Oui, c'est Anna, et c'est bien toi, Marc ? » (SYN + ACK) — « Oui, c'est Marc. » (ACK). Après ce triple échange, la vraie conversation peut commencer.</p></td>
</tr>
</tbody>
</table>

### 5.2 Numérotation et acquittements

TCP numérote chaque octet envoyé. Le récepteur **acquitte** (confirme) ce qu'il a reçu en indiquant le numéro du prochain octet attendu. Si un acquittement n'arrive pas dans un certain délai, l'émetteur **retransmet** les données.

<img src="cours-sockets-complet-media/media/aa027a0e4d8776510282116ed8a096011eee0b1c.png" title="Figure 5.2 : acquittements et retransmission après une perte" style="width:3.94792in;height:4.16667in" alt="Figure 5.2 : acquittements et retransmission après une perte" />

*Figure 5.2 : acquittements et retransmission après une perte*

### 5.3 Le contrôle de flux

Un émetteur rapide peut submerger un récepteur lent. Le récepteur annonce donc en permanence la **fenêtre** : la quantité de données qu'il accepte de recevoir avant d'acquitter.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Exemple de la vie courante : le verre d'eau</strong></p>
<p>Vous remplissez un verre avec une carafe. Si vous versez trop vite, ça déborde ; il faut ajuster au rythme de celui qui boit. La fenêtre TCP, c'est la place qu'il reste dans le verre.</p></td>
</tr>
</tbody>
</table>

### 5.4 Le contrôle de congestion

Le réseau lui-même peut être saturé. TCP commence doucement, **accélère tant que tout va bien**, et **ralentit dès qu'il détecte des pertes**. Cela évite l'effondrement du réseau quand tout le monde envoie en même temps.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Exemple de la vie courante : l'autoroute</strong></p>
<p>Quand le trafic devient dense, chacun lève le pied : le flux global reste fluide. Si tout le monde accélérait pour doubler, l'embouteillage serait pire pour tous.</p></td>
</tr>
</tbody>
</table>

### 5.5 Fermer la connexion

Chaque sens de la communication se ferme séparément : chacun annonce qu'il n'a plus rien à envoyer (**FIN**) et l'autre confirme (**ACK**). Le premier qui ferme garde la connexion en attente un moment (**TIME_WAIT**) pour être sûr que les derniers messages ne se perdent pas.

<img src="cours-sockets-complet-media/media/c0b8454f30266772c3aa2e415efd76c0757ab238.png" title="Figure 5.3 : la fermeture d&#39;une connexion TCP" style="width:4.54167in;height:4.16667in" alt="Figure 5.3 : la fermeture d&#39;une connexion TCP" />

*Figure 5.3 : la fermeture d'une connexion TCP*

### 5.6 Les états d'une connexion

<img src="cours-sockets-complet-media/media/e3743c8cd393970b94e51a4179697d9fe90cc3b2.png" title="Figure 5.4 : états simplifiés d&#39;une connexion TCP" style="width:3.125in;height:5.19792in" alt="Figure 5.4 : états simplifiés d&#39;une connexion TCP" />

*Figure 5.4 : états simplifiés d'une connexion TCP*

| **État**              | **Signification**                                                                      |
|-----------------------|----------------------------------------------------------------------------------------|
| LISTEN (écoute)       | Le serveur est prêt à accepter des demandes de connexion                               |
| SYN_SENT              | Le client a envoyé sa demande et attend la réponse                                     |
| SYN_RECEIVED          | Le serveur a reçu la demande et attend la confirmation finale                          |
| ESTABLISHED (établi)  | La connexion est ouverte, les données circulent                                        |
| FIN_WAIT / CLOSE_WAIT | Un des côtés a demandé la fermeture, l'autre doit encore répondre                      |
| TIME_WAIT             | Attente de sécurité après fermeture (quelques dizaines de secondes à quelques minutes) |

### 5.7 L'en-tête TCP : l'essentiel

| **Champ**                             | **Rôle**                                                      |
|---------------------------------------|---------------------------------------------------------------|
| Port source, port destination         | Identifient les programmes aux deux extrémités                |
| Numéro de séquence                    | Position du premier octet transporté dans le flux             |
| Numéro d'acquittement                 | Prochain octet attendu par l'émetteur de ce segment           |
| Drapeaux (flags) : SYN, ACK, FIN, RST | Ouvrir, confirmer, fermer proprement, interrompre brutalement |
| Fenêtre                               | Quantité de données que le récepteur peut encore accepter     |
| Somme de contrôle                     | Détecter une corruption des données                           |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>À retenir</strong></p>
<p>TCP établit une connexion en <strong>3 temps</strong> (SYN, SYN+ACK, ACK) et la ferme par des <strong>FIN</strong>.</p>
<p>Il numérote, acquitte et <strong>retransmet</strong> : l'application reçoit un flux complet et dans l'ordre.</p>
<p>Il régule le débit : <strong>contrôle de flux</strong> (récepteur) et <strong>contrôle de congestion</strong> (réseau).</p></td>
</tr>
</tbody>
</table>

## Chapitre 6. UDP : la communication légère

**UDP** (User Datagram Protocol) est volontairement minimaliste : il ajoute simplement les ports à IP. Chaque message, appelé **datagramme**, est envoyé seul, sans établissement de connexion, sans acquittement et sans garantie d'ordre.

<img src="cours-sockets-complet-media/media/e769ac9d2ac10423054657b4f17e4c6bfef9f71c.png" title="Figure 6.1 : des datagrammes envoyés sans garantie" style="width:4.61458in;height:3.4375in" alt="Figure 6.1 : des datagrammes envoyés sans garantie" />

*Figure 6.1 : des datagrammes envoyés sans garantie*

### 6.1 Ce qu'UDP fait et ne fait pas

| **UDP fait**                                                | **UDP ne fait pas**                     |
|-------------------------------------------------------------|-----------------------------------------|
| Indiquer les ports source et destination                    | Établir une connexion                   |
| Vérifier que le datagramme n'est pas corrompu               | Garantir l'arrivée du datagramme        |
| Conserver les frontières : un envoi = un message reçu       | Garantir l'ordre d'arrivée              |
| Envoyer vers plusieurs machines (diffusion, multidiffusion) | Régler le débit ou éviter la congestion |

L'en-tête UDP ne compte que **8 octets** (port source, port destination, longueur, somme de contrôle), contre 20 octets minimum pour TCP.

### 6.2 Quand la fiabilité est gérée par l'application

Si une application utilise UDP mais veut un minimum de fiabilité, c'est à elle de la prévoir : numéroter ses messages, redemander ceux qui manquent, abandonner les trop vieux. Les protocoles modernes comme **QUIC** (base de HTTP/3) reconstruisent ainsi des fonctions de TCP au-dessus d'UDP, avec plus de souplesse.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Exemple de la vie courante : la visioconférence</strong></p>
<p>Si une image arrive avec 200 ms de retard, elle est inutile : la conversation a déjà continué. Mieux vaut l'oublier et afficher la suivante. Redemander l'image perdue, comme le ferait TCP, rendrait l'appel saccadé.</p></td>
</tr>
</tbody>
</table>

### 6.3 Diffusion et multidiffusion

- **Unicast** : un émetteur vers un seul destinataire (cas général).

- **Broadcast** : un message pour toutes les machines du réseau local (utilisé par exemple pour découvrir des équipements).

- **Multicast** : un message pour un groupe de machines qui se sont inscrites (télévision sur IP, flux en direct).

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>À retenir</strong></p>
<p>UDP envoie des <strong>datagrammes indépendants</strong> : rapide, léger, sans garantie.</p>
<p>Il conserve les <strong>frontières des messages</strong>, contrairement à TCP.</p>
<p>Il convient quand le <strong>temps</strong> compte plus que l'exhaustivité.</p></td>
</tr>
</tbody>
</table>

## Chapitre 7. Le cycle de vie d'un socket

Quel que soit le langage, un échange par sockets suit toujours les **mêmes étapes**. Les noms ci-dessous sont ceux de l'interface historique de Berkeley, repris dans pratiquement tous les langages (parfois sous forme de méthodes d'une classe).

<img src="cours-sockets-complet-media/media/49e538851ec3d9e7ce976492f4732da913c2abf7.png" title="Figure 7.1 : cycle de vie d&#39;une communication en mode flux (TCP)" style="width:5.1875in;height:5.41667in" alt="Figure 7.1 : cycle de vie d&#39;une communication en mode flux (TCP)" />

*Figure 7.1 : cycle de vie d'une communication en mode flux (TCP)*

| **Étape**    | **Primitive classique** | **Rôle**                                                                             | **Qui ?**         |
|--------------|-------------------------|--------------------------------------------------------------------------------------|-------------------|
| Créer        | socket                  | Demander au système un nouveau socket (choix du type : flux ou datagramme)           | Serveur et client |
| Lier         | bind                    | Associer le socket à un port (et une adresse locale) : « Voici mon numéro »          | Serveur           |
| Écouter      | listen                  | Passer en mode attente, avec une file pour les demandes en cours                     | Serveur           |
| Accepter     | accept                  | Prendre la prochaine demande de connexion : crée un nouveau socket dédié à ce client | Serveur           |
| Se connecter | connect                 | Demander l'ouverture d'une connexion vers IP:port                                    | Client            |
| Envoyer      | send                    | Transmettre des données                                                              | Les deux          |
| Recevoir     | recv                    | Lire les données arrivées (attend s'il n'y en a pas)                                 | Les deux          |
| Fermer       | close                   | Libérer le socket et terminer la communication                                       | Les deux          |

### 7.1 Le serveur a deux sortes de sockets

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Attention</strong></p>
<p>C'est le point le plus souvent mal compris : après accept, le serveur dispose de <strong>deux types de sockets</strong>. Le <strong>socket d'écoute</strong> reste sur le port connu et ne sert qu'à accueillir de nouveaux clients. Pour chaque client accepté, le système crée un <strong>socket de service</strong> qui sert uniquement à dialoguer avec lui.</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Exemple de la vie courante : l'accueil d'un hôtel</strong></p>
<p>La réception (socket d'écoute) accueille chaque nouvel arrivant puis le confie à un employé (socket de service) qui s'occupe de lui. La réception redevient disponible pour le client suivant.</p></td>
</tr>
</tbody>
</table>

### 7.2 Et le client ?

Le client n'a pas besoin de choisir son port : le système lui en attribue un automatiquement (**port éphémère**) au moment de la connexion. Seul le **serveur** doit avoir un port connu à l'avance, sinon personne ne saurait où le joindre.

### 7.3 En mode datagramme (UDP)

La séquence est plus courte : pas de listen, accept ni connect. Le serveur crée un socket et le lie à un port ; il reçoit des datagrammes qui indiquent l'adresse de l'expéditeur, et répond à cette adresse. Le client envoie directement vers l'adresse du serveur.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>À retenir</strong></p>
<p>Serveur TCP : <strong>créer, lier, écouter, accepter</strong>, échanger, fermer.</p>
<p>Client TCP : <strong>créer, se connecter</strong>, échanger, fermer.</p>
<p>Le serveur manipule un <strong>socket d'écoute</strong> et un <strong>socket de service par client</strong>.</p>
<p>Seul le serveur a besoin d'un <strong>port connu</strong> ; le client reçoit un port éphémère.</p></td>
</tr>
</tbody>
</table>

## Chapitre 8. Les données sur le réseau

### 8.1 TCP transporte un flux d'octets, pas des messages

C'est la source d'erreurs la plus fréquente chez les débutants. TCP garantit que les octets arrivent dans l'ordre, mais **il ne conserve pas la découpe des envois**. Trois envois consécutifs peuvent être lus en un seul bloc, ou un seul envoi lu en plusieurs morceaux.

<img src="cours-sockets-complet-media/media/5f568477be0425552da3987f2252b31050606877.png" title="Figure 8.1 : l&#39;émetteur envoie des messages, le récepteur reçoit un flux" style="width:4.79167in;height:2.38542in" alt="Figure 8.1 : l&#39;émetteur envoie des messages, le récepteur reçoit un flux" />

*Figure 8.1 : l'émetteur envoie des messages, le récepteur reçoit un flux*

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Exemple de la vie courante : le tuyau d'arrosage</strong></p>
<p>Vous versez trois seaux d'eau dans un tuyau. À l'autre bout, l'eau sort en continu : on ne peut plus dire où finissait le premier seau et où commençait le deuxième. Si l'on veut séparer les messages, il faut convenir d'un repère.</p></td>
</tr>
</tbody>
</table>

### 8.2 Délimiter les messages

| **Méthode**      | **Principe**                                  | **Exemple**                           | **Avantage / limite**                                                     |
|------------------|-----------------------------------------------|---------------------------------------|---------------------------------------------------------------------------|
| Délimiteur       | Un caractère spécial marque la fin du message | PING⏎ HEURE⏎ (une ligne = un message) | Lisible et simple ; le délimiteur ne doit pas apparaître dans les données |
| Longueur d'abord | Un nombre annonce la taille de ce qui suit    | 5 BONJOUR puis 4 SALUT                | Adapté aux données binaires ; il faut lire la taille avant                |
| Taille fixe      | Tous les messages ont la même longueur        | Blocs de 16 octets                    | Très simple ; gaspille de la place ou limite le contenu                   |

### 8.3 Protocole texte ou protocole binaire ?

|                       | **Texte**                                       | **Binaire**                          |
|-----------------------|-------------------------------------------------|--------------------------------------|
| Lisibilité            | Lisible à l'œil (HTTP, SMTP)                    | Illisible sans outil                 |
| Taille                | Plus volumineux                                 | Compact                              |
| Débogage              | Facile : on peut tester avec un simple terminal | Demande un analyseur dédié           |
| Vitesse de traitement | Il faut analyser des chaînes de caractères      | Lecture directe des champs           |
| Exemples              | HTTP/1.1, SMTP, FTP                             | DNS, TLS, HTTP/2, protocoles de jeux |

### 8.4 L'ordre des octets (endianness)

Un nombre qui occupe plusieurs octets peut être rangé de deux façons en mémoire. Si l'émetteur et le récepteur ne s'accordent pas, 1 000 peut devenir 59 395. Les protocoles réseau imposent donc l'**ordre réseau** : le **gros-boutiste** (big-endian, l'octet de poids fort d'abord).

<img src="cours-sockets-complet-media/media/f5f168e94a8be4cf0201ed02df68acbb87884060.png" title="Figure 8.2 : deux façons de ranger le nombre 1 000 sur deux octets" style="width:5.41667in;height:2.5in" alt="Figure 8.2 : deux façons de ranger le nombre 1 000 sur deux octets" />

*Figure 8.2 : deux façons de ranger le nombre 1 000 sur deux octets*

### 8.5 Représenter les données : sérialisation et caractères

On ne peut envoyer sur le réseau que des octets. Pour transmettre une information structurée (un utilisateur, une commande), on la **sérialise** : on la transforme en suite d'octets selon un format convenu. Les formats courants sont **JSON** et **XML** (textuels), ou des formats binaires compacts.

Pour le texte, il faut aussi convenir d'un **encodage** : **UTF-8** est le standard actuel, il permet d'écrire les accents et tous les alphabets. Si l'émetteur écrit en UTF-8 et le récepteur lit en Latin-1, « é » devient « Ã© ».

### 8.6 Exemple : un petit protocole de messagerie

Imaginons un protocole texte très simple, où chaque message est une **ligne** terminée par un retour à la ligne. Voici ses règles, puis un dialogue.

| **Le client envoie** | **Le serveur répond**    | **Signification**               |
|----------------------|--------------------------|---------------------------------|
| BONJOUR nom          | OK Bienvenue nom         | Se présenter                    |
| MSG texte            | OK                       | Publier un message              |
| LISTE                | N puis N lignes          | Demander les derniers messages  |
| QUIT                 | AU REVOIR                | Terminer la conversation        |
| Toute autre ligne    | ERREUR commande inconnue | Réponse à une commande invalide |

> Client  : BONJOUR Camille
>
> Serveur : OK Bienvenue Camille
>
> Client  : MSG Salut tout le monde
>
> Serveur : OK
>
> Client  : LISTE
>
> Serveur : 1
>
> Serveur : Camille : Salut tout le monde
>
> Client  : DANCE
>
> Serveur : ERREUR commande inconnue
>
> Client  : QUIT
>
> Serveur : AU REVOIR

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>À retenir</strong></p>
<p>TCP transporte un <strong>flux d'octets</strong> sans frontières : c'est au protocole de <strong>délimiter les messages</strong>.</p>
<p>Il faut convenir d'un <strong>format</strong> (texte ou binaire), de l'<strong>ordre des octets</strong> et de l'<strong>encodage</strong> des caractères.</p>
<p>Un <strong>protocole applicatif</strong> est un contrat : commandes, réponses, erreurs.</p></td>
</tr>
</tbody>
</table>

# Partie D : Servir plusieurs clients

## Chapitre 9. Les modèles de serveurs

Un serveur réel doit répondre à **de nombreux clients en même temps**. Mais certains appels sont bloquants (par exemple, attendre qu'un client envoie une requête) : pendant qu'on attend un client, on ne peut pas s'occuper des autres. Il existe plusieurs stratégies.

### 9.1 Le serveur itératif : un client à la fois

<img src="cours-sockets-complet-media/media/2e86c735866db6b101ec3f9ae8f72aaaccfd436d.png" title="img/srv_iter.png" style="width:5.83333in;height:0.86458in" alt="img/srv_iter.png" />

Le serveur traite complètement un client avant de passer au suivant. **Simple**, mais un client lent bloque tous les autres. Convient à un petit outil de test ou à un service très bref.

### 9.2 Un processus ou un thread par client

<img src="cours-sockets-complet-media/media/998d800a1f2c2b6a9b913a85bb815f8ee8690b64.png" title="img/srv_thread.png" style="width:4.21875in;height:3.54167in" alt="img/srv_thread.png" />

À chaque connexion acceptée, le serveur lance un **thread** (ou un processus) dédié à ce client. Les clients sont traités **en parallèle** et chacun a son déroulement simple et linéaire. Inconvénients : chaque thread consomme de la mémoire, et à partir de quelques milliers de clients simultanés, le système s'essouffle.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Exemple de la vie courante : un restaurant avec un serveur par table</strong></p>
<p>Chaque table a son propre serveur, qui lui consacre toute son attention. C'est agréable pour le client, mais il faut beaucoup de personnel si la salle est pleine.</p></td>
</tr>
</tbody>
</table>

### 9.3 Le pool de threads : une équipe de taille fixe

<img src="cours-sockets-complet-media/media/265d901d8c398035017ceb0edbc44ad692a46478.png" title="img/srv_pool.png" style="width:3.54167in;height:3.125in" alt="img/srv_pool.png" />

On crée à l'avance un nombre limité de threads. Les clients attendent dans une file et sont pris en charge dès qu'un thread se libère. Le nombre de ressources reste **maîtrisé**, mais si tous les threads sont occupés, les nouveaux clients patientent.

### 9.4 Le multiplexage : un seul thread surveille tout

<img src="cours-sockets-complet-media/media/b7ba003ec050626f886fa6cb44cd763f6dd6c99b.png" title="img/srv_mux.png" style="width:4.85417in;height:2.91667in" alt="img/srv_mux.png" />

Un seul thread demande au système : « **Parmi tous mes sockets, lesquels ont quelque chose à lire ?** » grâce à des appels comme select, poll ou epoll. Le serveur ne s'occupe que des sockets prêts : il ne bloque jamais sur un client inactif. Cette approche, dite **événementielle** (utilisée par nginx, Node.js, Redis), supporte des dizaines de milliers de connexions, au prix d'un programme plus délicat à écrire.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Exemple de la vie courante : le serveur qui fait le tour des tables</strong></p>
<p>Un seul serveur surveille toute la salle et ne s'approche d'une table que lorsqu'un client lève la main. Comme les clients passent l'essentiel du temps à lire la carte ou à manger, un seul serveur suffit pour beaucoup de tables.</p></td>
</tr>
</tbody>
</table>

### 9.5 Comparaison

| **Modèle**        | **Simplicité** | **Parallélisme**  | **Nombre de clients**         | **Point faible**                  |
|-------------------|----------------|-------------------|-------------------------------|-----------------------------------|
| Itératif          | Très simple    | Aucun             | Très faible                   | Un client lent bloque tout        |
| Thread par client | Simple         | Oui               | Quelques centaines à milliers | Mémoire, coût des threads         |
| Pool de threads   | Moyenne        | Oui, limité       | Milliers                      | File d'attente si tout est occupé |
| Multiplexage      | Délicat        | Oui (concurrence) | Dizaines de milliers et plus  | Code plus complexe                |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Attention</strong></p>
<p>Dès que plusieurs threads accèdent à une <strong>donnée partagée</strong> (un compteur, une liste de clients connectés), il faut la protéger avec un <strong>verrou (mutex)</strong> pour éviter les conflits d'accès. Un <strong>sémaphore</strong> permet de limiter le nombre de clients servis en même temps. Ces outils de synchronisation font l'objet d'une séance dédiée.</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Le problème « C10K »</strong></p>
<p>Dans les années 1990, un serveur capable de gérer <strong>10 000 connexions simultanées</strong> relevait de l'exploit. Ce défi a conduit à l'invention de mécanismes efficaces (epoll, I/O asynchrones) et reste une référence pour penser le passage à l'échelle.</p></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>À retenir</strong></p>
<p>Quatre stratégies : <strong>itératif</strong>, <strong>thread par client</strong>, <strong>pool de threads</strong>, <strong>multiplexage</strong>.</p>
<p>Plus le modèle est performant, plus il est <strong>complexe</strong> à programmer.</p>
<p>Avec des threads, les <strong>données partagées</strong> doivent être protégées.</p></td>
</tr>
</tbody>
</table>

## Chapitre 10. Entrées-sorties bloquantes et non bloquantes

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><img src="cours-sockets-complet-media/media/c401b7c94e53ec3f59301b71c56efbdbf2328712.png" title="Figure 10.1 : appel bloquant" style="width:1.98958in;height:3.75in" alt="Figure 10.1 : appel bloquant" /></p>
<p><em>Figure 10.1 : appel bloquant</em></p></td>
<td><p><img src="cours-sockets-complet-media/media/c21adad7a13ae3ae0b6e4d293a24f38a2984309d.png" title="Figure 10.2 : appel non bloquant" style="width:1.66667in;height:3.75in" alt="Figure 10.2 : appel non bloquant" /></p>
<p><em>Figure 10.2 : appel non bloquant</em></p></td>
</tr>
</tbody>
</table>

Par défaut, les opérations sur un socket sont **bloquantes** : lire quand aucune donnée n'est arrivée met le programme **en attente**, sans consommer de processeur, jusqu'à l'arrivée des données. En mode **non bloquant**, l'appel rend la main immédiatement en disant « rien pour l'instant ».

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Exemple de la vie courante : attendre un appel important</strong></p>
<p><strong>Bloquant</strong> : vous restez assis près du téléphone sans rien faire jusqu'à ce qu'il sonne. <strong>Non bloquant</strong> : vous continuez vos occupations et vous allez regarder de temps en temps si quelqu'un a appelé.</p></td>
</tr>
</tbody>
</table>

|               | **Bloquant**                              | **Non bloquant**                                              |
|---------------|-------------------------------------------|---------------------------------------------------------------|
| Programmation | Simple, linéaire                          | Plus complexe : il faut gérer le « pas encore »               |
| Attente       | Le programme (le thread) dort             | Le programme continue et revient plus tard                    |
| Risque        | Rester coincé si l'autre ne répond jamais | Tourner en boucle (attente active) et gaspiller le processeur |
| Associé à     | Un thread par client                      | Le multiplexage                                               |

### 10.1 Les délais maximum (timeouts)

Un appel bloquant peut attendre **indéfiniment** si l'autre machine plante ou si le câble est débranché. Il faut donc **toujours prévoir un délai maximum** : au-delà, on abandonne ou on réessaie. Même un client simple doit prévoir un timeout de connexion et un timeout de lecture.

### 10.2 Attente active ou attente passive

- **Attente active** : on interroge en boucle « y a-t-il quelque chose ? » : le processeur travaille pour rien. À éviter.

- **Attente passive** : on demande au système de nous réveiller quand quelque chose arrive. C'est ce que font les appels bloquants et le multiplexage.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>À retenir</strong></p>
<p>Bloquant = le programme <strong>attend</strong>. Non bloquant = il <strong>continue</strong> et revient voir.</p>
<p>Prévoir toujours un <strong>timeout</strong> pour ne pas attendre indéfiniment.</p>
<p>Éviter l'<strong>attente active</strong> : elle gaspille le processeur.</p></td>
</tr>
</tbody>
</table>

# Partie E : Aller plus loin

## Chapitre 11. Robustesse et gestion des erreurs

Un réseau n'est **jamais** parfaitement fiable : câbles débranchés, machines éteintes, pare-feu, serveurs saturés… Un programme réseau doit s'attendre à ce que **chaque opération puisse échouer** et prévoir quoi faire dans ce cas.

<img src="cours-sockets-complet-media/media/2eae92948f502c93d6f4532c5c584a323d3c69ba.png" title="Figure 11.1 : ce qui peut se passer à la connexion" style="width:4.9375in;height:2.70833in" alt="Figure 11.1 : ce qui peut se passer à la connexion" />

*Figure 11.1 : ce qui peut se passer à la connexion*

<img src="cours-sockets-complet-media/media/fa1100c61ea30b12b3ae3b57b58c891dbb651501.png" title="Figure 11.2 : ce qui peut se passer pendant l&#39;échange" style="width:5.05208in;height:2.29167in" alt="Figure 11.2 : ce qui peut se passer pendant l&#39;échange" />

*Figure 11.2 : ce qui peut se passer pendant l'échange*

### 11.1 Les erreurs les plus courantes

| **Message typique**                    | **Cause probable**                                                            | **Que faire ?**                                                     |
|----------------------------------------|-------------------------------------------------------------------------------|---------------------------------------------------------------------|
| Connection refused (connexion refusée) | La machine est joignable mais aucun programme n'écoute sur ce port            | Vérifier que le serveur est lancé et le bon port                    |
| Timeout (délai dépassé)                | Machine éteinte, adresse erronée ou pare-feu qui ignore la demande            | Vérifier l'adresse, le pare-feu, la connectivité (ping)             |
| Host not found / DNS                   | Le nom n'est pas résolu                                                       | Vérifier l'orthographe, le DNS, essayer avec l'adresse IP           |
| Address already in use                 | Le port est déjà utilisé (autre programme ou ancienne connexion en TIME_WAIT) | Fermer l'autre programme ou autoriser la réutilisation de l'adresse |
| Connection reset by peer               | L'autre côté a interrompu brutalement la connexion                            | Traiter comme une déconnexion, ne pas planter                       |
| Broken pipe                            | Écriture sur une connexion déjà fermée par l'autre côté                       | Arrêter l'envoi et nettoyer                                         |
| Lecture de 0 octet                     | L'autre côté a fermé proprement : fin du flux                                 | Fermer à son tour                                                   |

### 11.2 TIME_WAIT et CLOSE_WAIT : deux états à connaître

- **TIME_WAIT** : normal. Le côté qui a fermé en premier garde la connexion en mémoire un moment. Beaucoup de TIME_WAIT peuvent empêcher de relancer un serveur sur le même port tout de suite.

- **CLOSE_WAIT** : souvent le signe d'un **bug**. L'autre côté a fermé, mais notre programme n'a pas encore fermé son socket. Une accumulation de CLOSE_WAIT révèle des sockets « oubliés ».

### 11.3 Les connexions « mortes »

Si une machine plante ou si un câble est coupé sans fermeture propre, l'autre côté **ne le sait pas** et croit la connexion toujours ouverte. On s'en protège par des délais maximum, par des messages de **vérification de présence** (« keep-alive », ou un message régulier du protocole) et en fermant les connexions inactives depuis trop longtemps.

### 11.4 Bonnes pratiques

- Vérifier le **résultat de chaque opération** réseau.

- Définir des **délais maximum** (connexion, lecture).

- **Fermer** toujours les sockets, y compris en cas d'erreur.

- **Valider** ce qui vient du réseau : taille maximale, format attendu, caractères autorisés.

- **Limiter** le nombre de clients et la taille des messages pour ne pas saturer le serveur.

- **Journaliser** les événements (connexions, erreurs) pour comprendre les pannes.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>À retenir</strong></p>
<p>Sur un réseau, <strong>tout peut échouer</strong> : chaque appel doit être contrôlé.</p>
<p>Distinguer <strong>fermeture propre</strong> (lecture de 0 octet) et <strong>coupure brutale</strong> (erreur).</p>
<p>Toujours prévoir des <strong>timeouts</strong>, fermer les sockets et <strong>valider les entrées</strong>.</p></td>
</tr>
</tbody>
</table>

## Chapitre 12. Sécurité

Un socket ouvert, c'est une **porte ouverte sur le réseau**. Toute application qui écoute sur un port doit être conçue en pensant que quelqu'un, quelque part, peut lui envoyer n'importe quoi.

### 12.1 Les risques

| **Risque**                   | **Description**                                                              | **Exemple**                              |
|------------------------------|------------------------------------------------------------------------------|------------------------------------------|
| Écoute (sniffing)            | Un tiers lit les données qui passent en clair                                | Mot de passe lisible sur un Wi-Fi public |
| Usurpation                   | Se faire passer pour un autre (adresse, serveur, utilisateur)                | Faux site imitant une banque             |
| Modification                 | Un tiers altère les données en transit                                       | Montant d'un virement modifié            |
| Déni de service (DoS / DDoS) | Saturer un serveur pour qu'il ne réponde plus                                | Millions de fausses requêtes simultanées |
| Scan de ports                | Recenser les ports ouverts pour chercher une faille                          | Outil qui teste les ports d'une machine  |
| Entrées malveillantes        | Envoyer des données inattendues pour faire planter ou détourner le programme | Message gigantesque, caractères spéciaux |

### 12.2 Le pare-feu et le NAT

Un **pare-feu** (firewall) filtre le trafic selon des règles : adresses, ports, sens des connexions. Le **NAT** (Network Address Translation) permet à tout un réseau privé de partager **une seule adresse publique** : la box réécrit les adresses au passage.

<img src="cours-sockets-complet-media/media/5b5792140ee86a4d98c2f510e4b77b6c0ef4598f.png" title="Figure 12.1 : une box qui fait du NAT et du filtrage entre le réseau privé et Internet" style="width:5.83333in;height:1.92708in" alt="Figure 12.1 : une box qui fait du NAT et du filtrage entre le réseau privé et Internet" />

*Figure 12.1 : une box qui fait du NAT et du filtrage entre le réseau privé et Internet*

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Attention</strong></p>
<p>Conséquence pour un serveur : une machine placée derrière une box <strong>n'est pas joignable depuis Internet</strong> tant qu'on n'a pas configuré une <strong>redirection de port</strong> (le trafic arrivant sur tel port de la box est transmis à telle machine). Pour des tests en classe, le réseau local suffit.</p></td>
</tr>
</tbody>
</table>

### 12.3 Chiffrer avec TLS

Les données qui circulent en clair peuvent être lues. **TLS** (successeur de SSL) ajoute une couche de **chiffrement**, d'**authentification** du serveur (par un **certificat**) et de **contrôle d'intégrité**. C'est lui qui fait passer HTTP à **HTTPS**, et SMTP, IMAP ou FTP à leurs versions sécurisées.

<img src="cours-sockets-complet-media/media/73176c2bd37a669be7ac84b5b3a770c530444b97.png" title="Figure 12.2 : principe de l&#39;établissement d&#39;une session TLS" style="width:5.38542in;height:4.16667in" alt="Figure 12.2 : principe de l&#39;établissement d&#39;une session TLS" />

*Figure 12.2 : principe de l'établissement d'une session TLS*

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Exemple de la vie courante : la lettre scellée</strong></p>
<p>Sans TLS, vos données voyagent comme une carte postale que chaque facteur peut lire. Avec TLS, elles voyagent dans une enveloppe scellée dont seul le destinataire possède la clé, et le certificat prouve que le destinataire est bien celui qu'il prétend être.</p></td>
</tr>
</tbody>
</table>

### 12.4 Un exemple d'attaque : le SYN flood

L'attaquant envoie une multitude de demandes de connexion (SYN) avec de fausses adresses. Le serveur répond à chacune et réserve des ressources en attendant la suite, qui ne vient jamais. Quand sa file d'attente est pleine, il refuse les vrais clients.

<img src="cours-sockets-complet-media/media/cf4588defebddc4fde12db09f8441d42bc594679.png" title="Figure 12.3 : principe d&#39;une attaque par SYN flood" style="width:5.32292in;height:3.95833in" alt="Figure 12.3 : principe d&#39;une attaque par SYN flood" />

*Figure 12.3 : principe d'une attaque par SYN flood*

### 12.5 Bonnes pratiques

- **Chiffrer** les échanges sensibles (TLS) et ne jamais envoyer de mot de passe en clair.

- **Ne pas faire confiance** aux données reçues : les valider systématiquement.

- Ouvrir **le minimum de ports** et les protéger par un pare-feu.

- Appliquer le **principe du moindre privilège** : ne pas lancer un serveur avec des droits d'administrateur sans nécessité.

- Garder les logiciels **à jour** et limiter le nombre de connexions par client.

- **Journaliser** pour repérer les comportements anormaux.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>À retenir</strong></p>
<p>Écouter sur un port, c'est s'exposer : <strong>valider, limiter, chiffrer</strong>.</p>
<p><strong>Pare-feu</strong> et <strong>NAT</strong> protègent mais compliquent l'accès aux serveurs derrière une box.</p>
<p><strong>TLS</strong> apporte confidentialité, authentification et intégrité.</p></td>
</tr>
</tbody>
</table>

## Chapitre 13. Les sockets dans le monde réel

### 13.1 Des protocoles construits sur des sockets

Tous les services d'Internet sont des **protocoles applicatifs** qui utilisent des sockets. Aucune magie : un client ouvre une connexion vers un port connu et échange des messages selon des règles.

| **Protocole** | **Port**       | **Transport**               | **Rôle**                                          |
|---------------|----------------|-----------------------------|---------------------------------------------------|
| HTTP / HTTPS  | 80 / 443       | TCP (UDP avec HTTP/3)       | Pages web, API                                    |
| SMTP          | 25 / 587       | TCP                         | Envoi de courriels                                |
| IMAP / POP3   | 143 / 110      | TCP                         | Lecture de courriels                              |
| DNS           | 53             | UDP (TCP si réponse longue) | Noms de domaine                                   |
| SSH           | 22             | TCP                         | Accès distant sécurisé                            |
| FTP           | 21 (+ données) | TCP                         | Transfert de fichiers                             |
| DHCP          | 67 / 68        | UDP                         | Attribution automatique d'adresses IP             |
| NTP           | 123            | UDP                         | Synchronisation de l'heure                        |
| WebSocket     | 80 / 443       | TCP                         | Communication bidirectionnelle dans le navigateur |

### 13.2 Un exemple : HTTP

<img src="cours-sockets-complet-media/media/5783c7791ed0a2362886863379f164a21d7e468e.png" title="Figure 13.1 : un échange HTTP au-dessus d&#39;un socket TCP" style="width:4.76042in;height:2.91667in" alt="Figure 13.1 : un échange HTTP au-dessus d&#39;un socket TCP" />

*Figure 13.1 : un échange HTTP au-dessus d'un socket TCP*

**HTTP** est un protocole texte. Le client envoie une requête composée d'une ligne (méthode et chemin), d'en-têtes et éventuellement d'un corps ; le serveur répond avec un **code de statut** et le contenu.

| **Code**  | **Signification** | **Code** | **Signification**         |
|-----------|-------------------|----------|---------------------------|
| 200       | OK                | 404      | Page introuvable          |
| 301 / 302 | Redirection       | 500      | Erreur interne du serveur |
| 403       | Accès interdit    | 503      | Service indisponible      |

### 13.3 Les outils pour observer et diagnostiquer

| **Outil**                         | **À quoi il sert**                         | **Ce qu'il montre**                         |
|-----------------------------------|--------------------------------------------|---------------------------------------------|
| ping                              | Tester si une machine répond               | Temps de réponse, pertes                    |
| traceroute (tracert sous Windows) | Voir le chemin suivi jusqu'à une machine   | La liste des routeurs traversés             |
| nslookup, dig                     | Interroger le DNS                          | L'adresse IP associée à un nom              |
| netstat, ss                       | Lister les sockets de la machine           | Ports en écoute, connexions et leur état    |
| netcat (nc), telnet               | Se connecter à un port à la main           | On « parle » directement à un serveur texte |
| curl                              | Faire une requête web en ligne de commande | Requête et réponse HTTP                     |
| Wireshark                         | Capturer et analyser les trames            | Chaque paquet, couche par couche            |

### 13.4 Lire la liste des sockets d'une machine

Voici un extrait typique de la sortie de ss (ou netstat). Chaque ligne est un socket.

> État     Adresse locale      Adresse distante      Programme
>
> LISTEN   0.0.0.0:22          0.0.0.0:\*             sshd
>
> LISTEN   0.0.0.0:80          0.0.0.0:\*             nginx
>
> ESTAB    192.168.1.10:80     192.168.1.20:52314    nginx
>
> ESTAB    192.168.1.10:80     192.168.1.21:40872    nginx
>
> TIME-WAIT 192.168.1.10:80    192.168.1.22:51200    -

- Les deux lignes **LISTEN** sont des sockets d'écoute : un serveur SSH (port 22) et un serveur web (port 80).

- Les lignes **ESTAB** sont deux clients connectés au serveur web, reconnaissables à leurs ports éphémères (52314 et 40872).

- La ligne **TIME-WAIT** est une connexion terminée récemment, en attente de nettoyage.

### 13.5 Lire une capture Wireshark

Une capture montre chaque trame. Voici l'ouverture d'une connexion web, telle qu'elle apparaît (simplifiée) : on retrouve la poignée de main en trois temps du chapitre 5.

| **N°** | **Source**         | **Destination**    | **Protocole** | **Information**              |
|--------|--------------------|--------------------|---------------|------------------------------|
| 1      | 192.168.1.20:52314 | 93.184.216.34:80   | TCP           | \[SYN\] demande de connexion |
| 2      | 93.184.216.34:80   | 192.168.1.20:52314 | TCP           | \[SYN, ACK\] acceptation     |
| 3      | 192.168.1.20:52314 | 93.184.216.34:80   | TCP           | \[ACK\] connexion établie    |
| 4      | 192.168.1.20:52314 | 93.184.216.34:80   | HTTP          | GET / HTTP/1.1               |
| 5      | 93.184.216.34:80   | 192.168.1.20:52314 | HTTP          | HTTP/1.1 200 OK              |
| 6      | 192.168.1.20:52314 | 93.184.216.34:80   | TCP           | \[FIN, ACK\] fermeture       |

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>À retenir</strong></p>
<p>Web, courriel, DNS, SSH… sont des <strong>protocoles applicatifs</strong> qui reposent sur des sockets TCP ou UDP.</p>
<p>On peut <strong>observer</strong> les sockets d'une machine (ss, netstat) et le trafic (<strong>Wireshark</strong>).</p>
<p>Avec netcat ou telnet, on peut dialoguer à la main avec un serveur texte : excellent pour comprendre.</p></td>
</tr>
</tbody>
</table>

# Fiches de synthèse

### Fiche 1. TCP et UDP en un coup d'œil

| **Critère**                       | **TCP**                                     | **UDP**                             |
|-----------------------------------|---------------------------------------------|-------------------------------------|
| Connexion                         | Oui (poignée de main en 3 temps)            | Non                                 |
| Fiabilité                         | Garantie : acquittements et retransmissions | Aucune garantie                     |
| Ordre des données                 | Respecté                                    | Non garanti                         |
| Unité de données                  | Flux d'octets sans frontières               | Datagrammes (frontières conservées) |
| Contrôle de flux et de congestion | Oui                                         | Non                                 |
| En-tête                           | 20 octets minimum                           | 8 octets                            |
| Vitesse                           | Plus lent                                   | Plus rapide                         |
| Diffusion à plusieurs             | Non                                         | Oui (broadcast, multicast)          |
| Usages                            | Web, courriel, fichiers, bases de données   | DNS, voix, vidéo, jeux, découverte  |

### Fiche 2. Les étapes de la communication

| **Étape** | **Serveur**                                        | **Client**             |
|-----------|----------------------------------------------------|------------------------|
| 1         | Créer un socket                                    | Créer un socket        |
| 2         | Lier à un port (bind)                              | —                      |
| 3         | Écouter (listen)                                   | —                      |
| 4         | Accepter un client (accept) : un socket par client | Se connecter (connect) |
| 5         | Recevoir et envoyer                                | Envoyer et recevoir    |
| 6         | Fermer le socket du client                         | Fermer le socket       |

### Fiche 3. Vocabulaire à ne pas confondre

| **Termes**                            | **Différence**                                                               |
|---------------------------------------|------------------------------------------------------------------------------|
| Adresse IP / port                     | L'IP désigne la machine, le port désigne le programme sur la machine         |
| Client / serveur                      | Deux rôles de programmes, pas deux types de machines                         |
| Socket d'écoute / socket de service   | Le premier accueille, le second dialogue avec un client précis               |
| Segment / datagramme / paquet / trame | Unités de données de la couche transport (TCP / UDP), internet, accès réseau |
| Bloquant / non bloquant               | Le programme attend ou continue quand rien n'est disponible                  |
| Protocole / socket                    | Le protocole fixe les règles du dialogue, le socket transporte les messages  |

### Fiche 4. Les trois questions à se poser avant de concevoir une application réseau

1.  **Quel transport ?** TCP si rien ne doit se perdre, UDP si la vitesse prime.

2.  **Quel protocole applicatif ?** Quels messages, quel format, comment délimiter, comment gérer les erreurs.

3.  **Quel modèle de serveur et quelle sécurité ?** Combien de clients, quels risques, faut-il chiffrer ?

# Glossaire

| **Terme**                 | **Définition**                                                                       |
|---------------------------|--------------------------------------------------------------------------------------|
| Accusé de réception (ACK) | Message confirmant qu'un ou plusieurs octets ont bien été reçus.                     |
| Adresse IP                | Numéro qui identifie une machine sur un réseau IP.                                   |
| Adresse MAC               | Identifiant d'une carte réseau, utilisé au sein d'un réseau local.                   |
| Bloquant                  | Se dit d'un appel qui attend qu'un événement se produise avant de rendre la main.    |
| Client                    | Programme qui initie la communication et demande un service.                         |
| Connexion                 | Lien logique établi entre deux programmes avant l'échange de données (TCP).          |
| Datagramme                | Message indépendant envoyé en UDP.                                                   |
| Descripteur               | Numéro attribué par le système pour désigner un socket ou un fichier ouvert.         |
| DNS                       | Annuaire d'Internet qui convertit les noms de domaine en adresses IP.                |
| Encapsulation             | Ajout d'un en-tête à chaque couche lors de l'envoi d'un message.                     |
| Endianness                | Ordre dans lequel les octets d'un nombre sont rangés ou transmis.                    |
| FIN                       | Drapeau TCP indiquant qu'un côté n'a plus rien à envoyer.                            |
| Flux d'octets             | Suite continue d'octets sans séparation entre les messages (TCP).                    |
| IPv4 / IPv6               | Deux versions du protocole IP, avec des adresses sur 32 et 128 bits.                 |
| Latence                   | Temps de trajet d'un message entre deux machines.                                    |
| Multiplexage              | Surveillance simultanée de plusieurs sockets par un seul thread.                     |
| NAT                       | Traduction d'adresses permettant à un réseau privé de partager une adresse publique. |
| Paquet                    | Unité de données de la couche IP.                                                    |
| Pare-feu                  | Dispositif qui filtre le trafic réseau selon des règles.                             |
| Port                      | Numéro (0 à 65 535) qui désigne un programme sur une machine.                        |
| Protocole                 | Ensemble de règles qui régissent un échange entre deux programmes.                   |
| Pool de threads           | Groupe de threads créés à l'avance et réutilisés pour traiter les clients.           |
| Retransmission            | Nouvel envoi de données dont l'accusé de réception n'est pas arrivé.                 |
| Serveur                   | Programme qui attend des demandes et fournit un service.                             |
| Sérialisation             | Transformation d'une donnée structurée en suite d'octets pour la transmettre.        |
| Socket                    | Point de terminaison d'une communication, identifié par une adresse IP et un port.   |
| SYN                       | Drapeau TCP utilisé pour demander l'ouverture d'une connexion.                       |
| TCP                       | Protocole de transport fiable, orienté connexion.                                    |
| Thread                    | Fil d'exécution à l'intérieur d'un processus.                                        |
| TLS                       | Protocole de chiffrement et d'authentification placé au-dessus de TCP.               |
| Timeout                   | Délai maximum d'attente au-delà duquel on abandonne une opération.                   |
| Trame                     | Unité de données de la couche accès réseau (Ethernet, Wi-Fi).                        |
| UDP                       | Protocole de transport sans connexion et sans garantie.                              |

### Pour aller plus loin

- Normes de référence : **RFC 9293** (TCP), **RFC 768** (UDP), **RFC 791** (IP), **RFC 9110** (HTTP) ; elles sont consultables gratuitement sur le site de l'IETF.

- « Beej's Guide to Network Programming » : un guide gratuit et très clair, pour passer à la programmation avec les sockets.

- Essayer : capturer ses propres échanges avec Wireshark pendant une navigation web, et retrouver les étapes de ce cours.
