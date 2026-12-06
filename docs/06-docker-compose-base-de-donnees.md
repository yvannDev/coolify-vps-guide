# 6. Docker Compose, PostgreSQL et Redis

## 6.1 Quand utiliser Docker Compose ?

Choisis Docker Compose lorsque plusieurs services forment une seule application : frontend, API, PostgreSQL, Redis, worker, etc.

Dans Coolify, tu peux connecter un dépôt Git contenant le fichier Compose ou créer un service Compose directement. Le dépôt Git est préférable lorsque tu veux versionner la définition et déclencher des déploiements à partir des changements du dépôt.

## 6.2 Exemple de stack

Le fichier [examples/docker-compose.yml](../examples/docker-compose.yml) fournit un modèle pédagogique comprenant :
- un frontend ;
- une API backend ;
- PostgreSQL ;
- Redis ;
- un volume persistant PostgreSQL.

Il doit être adapté à ton code, tes images, tes ports et tes variables avant utilisation. Il ne constitue pas une configuration universelle prête pour la production.

## 6.3 Comprendre le réseau

Dans un réseau Compose commun, les services peuvent se joindre par leur nom de service. Par exemple, le backend peut joindre PostgreSQL avec l'hôte `postgres` et Redis avec l'hôte `redis`.

Il n'est généralement pas nécessaire de publier les ports PostgreSQL et Redis sur Internet. Laisse-les accessibles uniquement sur le réseau privé Docker, sauf besoin d'administration externe correctement sécurisé.

## 6.4 Volumes persistants

Un conteneur peut être recréé lors d'un déploiement. Les données écrites uniquement dans son système de fichiers peuvent disparaître lorsque le conteneur est remplacé.

Pour PostgreSQL, le fichier Compose déclare un volume nommé. Docker stocke alors les données hors du cycle de vie du conteneur.

![Sauvegardes et stockage](images/strategie-sauvegarde.svg)

Points essentiels :
- un volume persistant n'est pas une sauvegarde ;
- ne supprime pas un volume pour résoudre une erreur de déploiement ;
- vérifie les chemins source et destination avant toute modification ;
- teste la lecture/écriture après avoir configuré un montage ;
- conserve une copie de sauvegarde hors du VPS.

## 6.5 PostgreSQL

Dans l'exemple, l'API utilise une URL interne de la forme :

```text
postgresql://app_user:mot_de_passe@postgres:5432/app_db
```

Adapte les identifiants et conserve le secret dans les variables de Coolify. Si tu utilises une ressource Database créée séparément dans Coolify, utilise l'URL interne fournie par l'interface et assure-toi que l'application et la base peuvent communiquer sur le réseau prévu.

Coolify peut planifier des sauvegardes cohérentes avec le moteur pour PostgreSQL et plusieurs autres moteurs. Consulte la page Backups de la base et configure une destination distante lorsque c'est possible.

## 6.6 Redis

Redis est un magasin de données en mémoire qui peut aussi assurer la persistance selon sa configuration. Il est couramment utilisé comme cache, broker ou file de tâches.

Ne le considère pas comme un remplacement automatique de PostgreSQL. Si les données Redis sont importantes, configure explicitement la persistance et une stratégie de sauvegarde adaptée. Le workflow de sauvegarde planifiée des bases de données Coolify ne couvre pas Redis, Dragonfly et KeyDB comme il couvre PostgreSQL.

## 6.7 Variables d'environnement et secrets

Dans Coolify :
1. ouvre la ressource ;
2. ouvre Environment Variables ;
3. ajoute les variables requises ;
4. vérifie lesquelles sont nécessaires au build et lesquelles sont nécessaires au runtime ;
5. sauvegarde puis redéploie si la configuration le demande.

Ne commite jamais un vrai `.env`. Utilise un `.env.example` sans secrets pour documenter les noms attendus.

## 6.8 Migrations de base de données

Une migration peut modifier irréversiblement la structure ou les données. Avant de déployer :
1. fais une sauvegarde vérifiée ;
2. lis le script de migration ;
3. vérifie sa compatibilité avec l'ancienne version ;
4. déploie selon une stratégie adaptée ;
5. vérifie l'application ;
6. prépare un plan de restauration.

Un rollback du conteneur backend n'annule pas les migrations SQL.
