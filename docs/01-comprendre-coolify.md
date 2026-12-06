# 1. Comprendre Coolify

## 1.1 Qu'est-ce que Coolify ?

Coolify est une plateforme open source auto-hébergeable qui facilite le déploiement et l'exploitation d'applications, de bases de données et de services sur des serveurs que tu contrôles.

On peut le comparer, dans son objectif, à une plateforme PaaS comme Heroku, Render ou certaines fonctions de Vercel. La différence importante est que tu fournis et administres l'infrastructure : le VPS, son système, son réseau, ses sauvegardes et sa sécurité.

Coolify n'est pas un hébergeur VPS et ne fournit pas gratuitement les ressources du serveur. Il orchestre des ressources Docker sur ton infrastructure.

## 1.2 Coolify, Docker et VPS : les rôles

| Élément | Rôle |
|---|---|
| VPS | Machine virtuelle louée chez un fournisseur |
| Linux | Système d'exploitation du VPS |
| Docker Engine | Exécute les conteneurs |
| Coolify | Interface et plan de contrôle qui pilote les déploiements |
| Proxy | Reçoit les requêtes HTTP/HTTPS et les dirige vers le bon conteneur |
| GitHub | Héberge le code source et déclenche éventuellement les déploiements |

Coolify configure et pilote Docker. Les applications tournent sous forme de ressources Docker sur le serveur choisi. Pour une ressource HTTP, le proxy installé sur le serveur qui héberge cette ressource dirige le trafic vers le conteneur correspondant.

![Architecture Coolify](images/architecture-coolify.svg)

## 1.3 Plan de contrôle et applications

Il faut distinguer deux éléments :

- **L'instance Coolify** : son tableau de bord, sa configuration, ses projets, ses ressources et son historique.
- **Les workloads** : tes applications, bases de données, services, volumes et réseaux Docker.

Si Coolify est indisponible, les conteneurs déjà lancés peuvent continuer à fonctionner. En revanche, tu peux perdre temporairement l'accès aux opérations de gestion et de déploiement. Le proxy et les applications ont leur propre cycle de vie.

## 1.4 Les concepts de l'interface

- **Project** : regroupe les ressources d'un projet.
- **Environment** : sépare par exemple `production`, `staging` et `development`.
- **Resource** : application, base de données ou service déployé.
- **Server** : machine sur laquelle une ressource sera exécutée.
- **Destination** : emplacement/réseau Docker associé au serveur.
- **Application** : code ou image à exécuter.
- **Database** : moteur de base de données géré comme ressource dédiée.
- **Service** : stack multi-conteneurs, souvent définie par Docker Compose.

## 1.5 Quel type de ressource choisir ?

| Besoin | Ressource conseillée |
|---|---|
| Application issue d'un dépôt Git | Application |
| Image Docker déjà construite | Application basée sur une image |
| Frontend + API + Redis + base SQL | Service Docker Compose |
| PostgreSQL seul avec paramètres gérés par Coolify | Database |
| Service prêt à l'emploi du catalogue | Service / one-click |

## 1.6 Ce que Coolify ne fait pas à ta place

Tu restes responsable de :

- payer et dimensionner le VPS ;
- mettre à jour Linux et sécuriser SSH ;
- gérer DNS, pare-feu et accès réseau ;
- protéger les secrets et les données ;
- planifier et tester les sauvegardes ;
- surveiller l'espace disque, la RAM et le CPU ;
- maintenir le code et les dépendances de tes applications.

**À retenir :** Coolify automatise une partie de l'exploitation, mais ne supprime pas les responsabilités d'un administrateur système.
