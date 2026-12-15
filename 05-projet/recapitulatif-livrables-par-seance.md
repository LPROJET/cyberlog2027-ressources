# Récapitulatif des livrables par séance (étudiants)

Ce que votre groupe doit avoir remis **à la fin de chaque séance**. Les livrables se déposent sur GitHub (branche, PR, `docs/`), dans le dépôt de votre groupe.

## S1 : Analyse, backlog, dépôt (ven. 8/01)

- [ ] Dépôt du groupe créé depuis `cyberlog2027-etudiant` ; tous les membres invités
- [ ] Backlog estimé et ordonné (`docs/04-backlog.md`) ; tableau de répartition des stories rempli
- [ ] 4 diagrammes de cadrage (collectifs), sur papier ou Visual Paradigm, avec description écrite
- [ ] Une branche par binôme et un premier test complété

## S2 : Sprint 1 : US-01 à US-04, US-10 (ven. 15/01)

- [ ] Stories du sprint 1 (US-01 à US-04, US-10) fusionnées dans `main`, CI verte
- [ ] PR relues par le binôme suivant (au moins 2 commentaires)
- [ ] 2 ou 3 diagrammes du binôme
- [ ] Rétrospective du sprint 1 (`docs/08-retrospectives.md`)

## S3 : Sprint 2, début : US-05, US-06, US-11 (mar. 19/01)

- [ ] US-05, US-06 fusionnées ; US-11 intégrée et expliquée
- [ ] `Integration.FichierExemple` à 4 alertes
- [ ] Planning du sprint 2 vérifié
- [ ] Un diagramme lié à votre story

## S3 bis : Sprint 2, milieu : US-13 threads, mutex, sémaphore (ven. 22/01)

- [ ] US-13 intégrée ; fiche d'expérience threads remplie (prédiction écrite, résultat observé)
- [ ] Sortie de ThreadSanitizer lue et commentée
- [ ] Diagramme des threads (`thread-data-race`, `thread-mutex` ou `thread-semaphore`) complété

## S4 : Sprint 2, fin : US-14 serveur, revue R2, conception (mar. 26/01)

- [ ] US-14 exploitée : serveur lancé, `client`, `rafale 4 20000` (`STATS requetes=80005`), comparaison avec `serveur_sans_mutex`
- [ ] Fiche d'exploitation complétée
- [ ] Doxygen : documentation générée, aucun avertissement
- [ ] Dossier de conception complet (`docs/03-conception.md`), recette jouée en Release (`docs/06-cahier-recette.md`)
- [ ] Rétrospective du sprint 2 ; page personnelle commencée

## S5 : Soutenances (ven. 29/01)

- [ ] Soutenance individuelle de 10 minutes, en français, sur votre **page personnelle**
- [ ] La page commune du binôme reste disponible
- [ ] Tag `v1.0.0` sur `main`

La note de soutenance porte sur la page personnelle et l'oral ; la page commune du binôme est conservée. Voir `11-soutenance/page-personnelle-modele.md`.

## Barème de la soutenance (note sur 20)

| Compétence | Poids | Points sur 20 | Ce qui est regardé |
|---|---|---|---|
| C01 Communiquer | 30 % | 6 | Structure de l'exposé sur votre page personnelle, clarté à l'oral, respect des 10 minutes, qualité des réponses |
| C03 Gérer un projet | 20 % | 4 | Recul sur la démarche : Scrum, Git et pull requests, rétrospective, décisions et justification |
| C08 Coder | 25 % | 5 | Démonstration de votre story, choix justifiés, tests d'abord, qualité du code, Doxygen sans avertissement |
| C10 Exploiter un réseau | 25 % | 5 | Serveur TCP (sémaphore, mutex), protocole PING/LOG/STATS/QUIT, cybersécurité, RGPD |

Chaque compétence est évaluée de 1 à 4 (1 = 25 %, 2 = 50 %, 3 = 75 %, 4 = 100 % des points). Les revues R1 (15/01) et R2 (26/01) ne sont **pas** notées.
