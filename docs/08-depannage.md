# 8. Dépannage et diagnostic

Cette section propose une démarche prudente. Commence par observer les symptômes et les logs. Évite les commandes destructrices telles que `docker system prune -a --volumes` sur un serveur en production.

## 8.1 Le tableau de bord ne s'ouvre pas

Vérifie :
- l'adresse IP et le port ;
- le pare-feu du fournisseur ;
- l'état des conteneurs ;
- l'espace disque et la mémoire ;
- les logs Coolify.

```bash
docker ps -a
df -h
free -h
sudo ss -tulpn
```

Le port direct du tableau de bord est généralement 8000. Si tu as déjà configuré le domaine et le proxy, vérifie plutôt DNS, ports 80/443 et certificat.

## 8.2 Le domaine ne fonctionne pas

```bash
dig +short app.example.com
```

Vérifie que :
- le DNS pointe vers le bon serveur ;
- le domaine est correctement renseigné dans la ressource ;
- le port interne est correct ;
- le proxy est opérationnel ;
- aucun autre service ne bloque les ports 80/443.

## 8.3 Le certificat HTTPS ne se génère pas

Vérifie :
- la résolution DNS publique ;
- l'accès entrant sur 80 et 443 ;
- l'absence d'un autre proxy concurrent ;
- la configuration CDN/proxy DNS ;
- les journaux du proxy et de la ressource.

Ne désactive pas la vérification TLS comme solution permanente.

## 8.4 Le conteneur redémarre en boucle

```bash
docker ps -a
docker logs NOM_DU_CONTENEUR --tail 200
```

Cherche :
- une variable d'environnement manquante ;
- une commande de démarrage incorrecte ;
- un port mal configuré ;
- une connexion base de données impossible ;
- une erreur de permission sur un volume ;
- un manque de mémoire.

## 8.5 L'API ne se connecte pas à PostgreSQL

Contrôle :
- que les deux services sont sur le même réseau ;
- que le nom d'hôte est le nom du service ou l'URL interne exacte ;
- que le port interne PostgreSQL est utilisé ;
- que les identifiants et le nom de base sont corrects ;
- que PostgreSQL est prêt avant les requêtes de l'API.

Ne remplace pas le nom de service par `localhost` : dans un conteneur backend, `localhost` désigne le conteneur backend lui-même.

## 8.6 Les données disparaissent après un redeploy

C'est souvent le signe que les fichiers étaient stockés uniquement dans le système de fichiers éphémère du conteneur.

Vérifie la configuration Persistent Storage ou le volume déclaré dans Compose. Ne supprime pas les volumes existants avant d'avoir identifié leur contenu et réalisé une sauvegarde.

## 8.7 Le disque est plein

```bash
df -h
docker system df
```

Identifie d'abord ce qui occupe l'espace : images, caches de build, logs, volumes ou sauvegardes. N'efface jamais les volumes de données pour libérer de l'espace sans procédure de migration et de sauvegarde.

## 8.8 Ressources système insuffisantes

```bash
free -h
uptime
top
docker stats
```

Si les builds consomment trop de mémoire, envisage :
- un VPS plus puissant ;
- des builds moins fréquents ;
- une meilleure gestion du cache ;
- des limites de ressources adaptées ;
- un serveur de build séparé si l'architecture le justifie.

## 8.9 Informations à collecter avant de demander de l'aide

Fournis :
- distribution et version Linux ;
- version Coolify ;
- type de ressource (Application, Database ou Service) ;
- méthode de build ;
- extrait pertinent des logs ;
- état des conteneurs ;
- configuration réseau non sensible.

Masque les IP privées si nécessaire, et surtout tous les mots de passe, tokens, clés privées, variables secrètes et chaînes de connexion.
