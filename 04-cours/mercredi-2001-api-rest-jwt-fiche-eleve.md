# API REST, JWT et sécurité : fiche à emporter (mercredi 20 janvier)

## 1. Une requête, une réponse

| | Requête | Réponse |
|---|---|---|
| 1re ligne | `GET /users/1 HTTP/1.1` | `HTTP/1.1 200 OK` |
| En-têtes | `Host`, `Authorization`, `Accept` | `Content-Type: application/json` |
| Corps | vide (GET) ou JSON (POST) | le JSON demandé |

## 2. Verbes et codes

| Verbe | Sens | Réponse type |
|---|---|---|
| GET | lire | 200 |
| POST | créer | 201 |
| PUT / PATCH | remplacer / modifier | 200 |
| DELETE | supprimer | 204 |

| Code | Sens |
|---|---|
| 400 | requête mal formée |
| 401 | non authentifié (qui êtes-vous ?) |
| 403 | interdit (vous n'avez pas le droit) |
| 404 | introuvable |
| 429 | trop de requêtes |
| 500 | erreur du serveur |

## 3. curl : commandes à copier

Voir une réponse avec ses en-têtes :

```bash
curl -i https://dummyjson.com/products/1
```

Envoyer du JSON (Linux, WSL, Git Bash) :

```bash
curl -X POST https://exemple.fr/api/logs -H "Content-Type: application/json" -d '{"ip":"203.0.113.9","niveau":"ERREUR"}'
```

Se connecter, puis utiliser le jeton (service d'essai DummyJSON ; identifiants de test sur `dummyjson.com/docs/auth`) :

```bash
curl -X POST https://dummyjson.com/auth/login -H "Content-Type: application/json" -d '{"username":"<identifiant de test>","password":"<mot de passe de test>"}'
curl https://dummyjson.com/auth/me -H "Authorization: Bearer <accessToken>"
```

Sous PowerShell, remplacer `curl` par `curl.exe` (sinon c'est un autre programme).

## 4. Lire un JWT (Linux, WSL, Git Bash)

```bash
T="<coller le jeton>"
echo "$T" | cut -d. -f2 | tr '_-' '/+' | base64 -d
```

Un JWT = `en-tête.charge.signature`. Il est **signé, pas chiffré** : on lit la charge, mais on ne peut pas la modifier sans casser la signature.

## 5. Sécuriser

- **HTTPS** partout ; jamais de jeton ni de mot de passe dans l'URL.
- Jetons **courts**, secrets **hors du code** et hors de Git.
- Droits **minimaux** ; vérifier que l'objet demandé appartient à l'utilisateur.
- **Valider** toutes les entrées ; **limiter** le débit ; **journaliser** sans mot de passe.

## 6. OWASP Top 10 : 2025

| # | Risque |
|---|---|
| A01 | Broken Access Control |
| A02 | Security Misconfiguration |
| A03 | Software Supply Chain Failures |
| A04 | Cryptographic Failures |
| A05 | Injection |
| A06 | Insecure Design |
| A07 | Authentication Failures |
| A08 | Software or Data Integrity Failures |
| A09 | Security Logging & Alerting Failures |
| A10 | Mishandling of Exceptional Conditions |

## 7. Exercices (réponses au verso, ou à demander)

**A.** `GET http://api.exemple.fr/users?token=eyJhb...` : trouve 2 problèmes.
**B.** `POST /login` avec `{"user":"alice","pwd":"1234"}` donne un jeton valable 1 an : trouve 2 problèmes.
**C.** `GET /factures/1042` marche. Que dois-tu tester ensuite, et quel risque cherches-tu ?

**Corrigé.** A : `http` en clair, et jeton dans l'URL. B : durée trop longue, mot de passe faible et pas de limite d'essais. C : `/factures/1043` ; contrôle d'accès cassé (A01).
