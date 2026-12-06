# 4. Domaine, DNS, HTTPS et sécurité

## 4.1 Comprendre le chemin réseau

Pour publier une application, le nom de domaine doit pointer vers l'adresse IP publique du serveur qui héberge la ressource.

Exemple :

| Type DNS | Nom | Valeur |
|---|---|---|
| A | `@` | `IP_DU_VPS` |
| A | `www` | `IP_DU_VPS` |
| A | `app` | `IP_DU_VPS` |
| A | `api` | `IP_DU_VPS` |

Les valeurs sont des exemples. Adapte-les à ton fournisseur DNS et à ton architecture. Si tu utilises un CDN ou un proxy DNS, suis aussi ses règles spécifiques.

![DNS, proxy et application](images/reseau-dns-https.svg)

## 4.2 Associer un domaine au tableau de bord

Crée par exemple :

```text
coolify.mondomaine.com
```

Dans Coolify, configure le domaine de l'instance selon les paramètres proposés par ta version. Le proxy doit pouvoir recevoir les requêtes HTTP/HTTPS et obtenir un certificat.

Attends la propagation DNS. Tu peux vérifier la résolution avec :

```bash
dig +short coolify.mondomaine.com
```

Le résultat doit correspondre à l'adresse attendue.

## 4.3 HTTPS et certificats

Coolify peut configurer le proxy et automatiser les certificats TLS pour les domaines correctement configurés.

Conditions habituelles :
- le DNS pointe vers le bon serveur ;
- les ports 80 et 443 sont accessibles depuis Internet ;
- aucun autre proxy ne monopolise ces ports ;
- le domaine saisi dans Coolify correspond au DNS ;
- les règles du fournisseur ou du CDN ne bloquent pas la validation.

Ne considère pas HTTPS comme actif tant que le navigateur ne montre pas un certificat valide.

## 4.4 Ports réseau

Pour une instance self-hosted accessible directement par IP, la documentation officielle indique notamment :

| Port TCP | Usage |
|---|---|
| 22 | SSH, sauf port personnalisé |
| 80 | HTTP et validation de certificats |
| 443 | HTTPS |
| 8000 | Tableau de bord direct |
| 6001 | Mises à jour temps réel en accès direct |
| 6002 | Terminal web en accès direct |

Les ports 6001 et 6002 sont associés à l'accès direct par IP. Lorsque le tableau de bord fonctionne via le proxy et son domaine, la documentation indique qu'on peut fermer l'accès public à 8000, 6001 et 6002.

N'ouvre pas automatiquement tous les ports. Les ports d'une application ou d'une base de données ne doivent être ouverts que si le besoin est compris et contrôlé.

## 4.5 Attention à UFW et Docker

La documentation de sécurité Coolify avertit que les ports publiés par Docker peuvent contourner certaines règles UFW. Ne considère donc pas UFW seul comme une protection suffisante.

Configure aussi le pare-feu réseau du fournisseur VPS. Vérifie les règles depuis une session SSH déjà ouverte et ne ferme jamais ton accès SSH avant d'avoir testé la nouvelle configuration.

## 4.6 Règles de sécurité minimales

- Autorise SSH uniquement depuis les IP nécessaires lorsque c'est possible.
- Garde 80/443 accessibles pour les sites publics.
- N'expose pas PostgreSQL, MySQL ou Redis publiquement sans raison précise.
- Utilise des mots de passe uniques et des secrets longs.
- Active 2FA/passkeys pour les comptes administrateurs si disponibles.
- Mets Linux, Coolify et tes images à jour.
- Sauvegarde hors du VPS.
- Surveille les connexions, logs, ressources et alertes.
- N'enregistre jamais les secrets dans Git.

## 4.7 Sous-domaines par service

Exemple d'organisation :

```text
coolify.example.com  -> tableau de bord
www.example.com      -> frontend
api.example.com      -> backend
```

Les communications internes entre conteneurs ne doivent pas nécessairement passer par les domaines publics. Une API peut joindre PostgreSQL via le nom de service ou l'URL interne fournie par Coolify, sur le réseau Docker approprié.
