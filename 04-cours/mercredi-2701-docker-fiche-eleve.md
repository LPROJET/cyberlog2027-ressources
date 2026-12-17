# Docker : fiche à emporter (mercredi 27 janvier)

## Les mots

| Mot | Ce que c'est |
|---|---|
| Image | la recette figée : système de base + programme compilé |
| Conteneur | un programme lancé à partir d'une image, isolé |
| Dockerfile | le fichier qui décrit comment construire l'image |
| Port publié | `-p 5000:5000` : le port du poste est relié au port du conteneur |
| Compose | un fichier qui décrit plusieurs conteneurs |

## Commandes de base

```bash
docker --version
docker run --rm hello-world
docker images
docker ps
docker ps -a
docker logs serveur
docker stop serveur
docker rm serveur
```

## Le Dockerfile de CyberLog (lecture)

Étape 1 : compiler et tester.

```dockerfile
FROM ubuntu:24.04 AS compilation
RUN apt-get update \
 && apt-get install -y --no-install-recommends g++ cmake make \
 && rm -rf /var/lib/apt/lists/*
WORKDIR /src
COPY CMakeLists.txt ./
COPY src ./src
COPY app ./app
COPY outils ./outils
COPY tests ./tests
COPY data ./data
RUN cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
 && cmake --build build -j2
RUN ctest --test-dir build --output-on-failure
```

Étape 2 : l'image finale.

```dockerfile
FROM ubuntu:24.04
RUN useradd --system --no-create-home cyberlog
COPY --from=compilation /src/build/serveur /src/build/serveur_sans_mutex /src/build/client /src/build/rafale /usr/local/bin/
USER cyberlog
EXPOSE 5000
ENTRYPOINT ["serveur"]
CMD ["5000", "4"]
```

## Construire, lancer, parler

```bash
docker build -t cyberlog:2027 .
docker run -d --name serveur -p 5000:5000 cyberlog:2027
docker logs serveur
docker exec -it serveur client 127.0.0.1 5000
```

Dans le client : `PING` (réponse `PONG`), `STATS`, `QUIT`.

## Arrêter proprement

```bash
docker rm -f serveur
docker run -d --init --name serveur -p 5000:5000 cyberlog:2027
docker stop serveur
docker rm serveur
```

Sans `--init`, `docker stop` met environ 10 secondes (code 137) ; avec, l'arrêt est immédiat.

## Compose (extrait)

```yaml
services:
  serveur:
    build: .
    image: cyberlog:2027
    ports:
      - "5000:5000"
    command: ["5000", "4"]
    init: true
```

```bash
docker compose up -d serveur
docker compose run --rm rafale
docker compose down
```

## Nettoyer

```bash
docker compose down
docker rm -f serveur
docker image prune
docker system df
```

## Sécurité en bref

- utilisateur sans droits (`USER`), image officielle avec version précise ;
- deux étapes pour ne livrer que le nécessaire ;
- aucun mot de passe ni clé dans l'image ni dans Git ;
- ne publier que le port utile.

## Questions de lecture

1. Que se passe-t-il si `ctest` échoue dans le Dockerfile ?
2. Pourquoi y a-t-il deux `FROM` ?
3. À quoi sert `USER cyberlog` ?
4. Quel port le serveur écoute-t-il, et combien de clients à la fois ?

Réponses : 1 la construction s'arrête ; 2 compiler puis livrer léger ; 3 limiter les droits ; 4 port 5000, 4 clients.

*Le vendredi 5 février, vous écrivez ces fichiers vous-mêmes : guide `2027-14-seance-docker-guide-etudiant`.*
