# Récupérer un token CSRF avec curl

## Principe

Le token CSRF est lié à la **session**. Il faut donc garder le cookie de
session entre la requête qui récupère le token et celle qui l'utilise.

## Les options curl utilisées

| Option | Rôle |
|--------|------|
| `-s`   | *silent* : masque la barre de progression et les stats, ne garde que le corps de la réponse. Pratique pour piper vers `grep`. |
| `-c fichier` | *cookie jar* : **écrit** les cookies reçus du serveur dans `fichier` (ici `cookies.txt`). C'est ce qui sauve le cookie de session. |
| `-b fichier` | *cookie* : **renvoie** les cookies de `fichier` dans la requête. C'est ce qui rejoue la session sauvée par `-c`. |

Mnémo : `-c` = **c**réer/capturer les cookies, `-b` = **b**alancer les cookies.

## Extraire le token

### Champ caché du formulaire (cas le plus courant)

```bash
curl -s -c cookies.txt http://TARGET/login \
  | grep -oP 'name="csrf_token"\s+value="\K[^"]+'
```

Adapte le nom du champ selon le framework :

- Django  → `csrfmiddlewaretoken`
- Laravel → `_token`
- Rails   → `authenticity_token`
- ASP.NET → `__RequestVerificationToken`

### Balise meta

```bash
curl -s -c cookies.txt http://TARGET/ \
  | grep -oP '<meta name="csrf-token" content="\K[^"]+'
```

### Cookie (ex. XSRF-TOKEN, csrftoken)

```bash
curl -s -c cookies.txt -o /dev/null http://TARGET/login
grep csrftoken cookies.txt | awk '{print $7}'
```

## Enchaîner récup + envoi

```bash
TOKEN=$(curl -s -c cookies.txt http://TARGET/login \
  | grep -oP 'name="csrf_token"\s+value="\K[^"]+')

curl -s -b cookies.txt http://TARGET/login \
  --data-urlencode "csrf_token=$TOKEN" \
  --data-urlencode "username=admin" \
  --data-urlencode "password=admin"
```

`-c` sur la 1re requête sauve la session, `-b` sur la 2e la rejoue avec le token.
