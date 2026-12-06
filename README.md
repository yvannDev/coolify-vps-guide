# Guide complet : déployer Coolify sur un VPS

Documentation pratique en français pour installer, sécuriser et exploiter **Coolify self-hosted** sur un serveur Linux.

> **Public visé :** développeurs qui connaissent les bases de Linux, SSH et Docker et souhaitent héberger leurs applications sur leur propre VPS.
>
> **État de la documentation :** rédigée le 6 décembre 2026 à partir de la documentation officielle Coolify consultée à cette date. Les interfaces et commandes peuvent évoluer : vérifiez toujours les pages officielles avant une opération de production.

## Ce que tu vas apprendre

- Choisir et préparer un VPS.
- Installer Coolify et comprendre son architecture.
- Configurer le DNS, le pare-feu, le domaine et HTTPS.
- Connecter GitHub et déployer une application.
- Déployer une stack Docker Compose avec frontend, backend, PostgreSQL et Redis.
- Gérer les variables d'environnement, volumes, logs et mises à jour.
- Sauvegarder séparément Coolify, les bases de données et les fichiers.
- Diagnostiquer les problèmes courants.

## Architecture de ce dépôt

```text
coolify-vps-guide/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── 01-comprendre-coolify.md
│   ├── 02-choisir-et-preparer-le-vps.md
│   ├── 03-installer-coolify.md
│   ├── 04-domaine-dns-https-securite.md
│   ├── 05-deployer-une-application.md
│   ├── 06-docker-compose-base-de-donnees.md
│   ├── 07-sauvegardes-maintenance.md
│   ├── 08-depannage.md
│   └── images/
└── examples/
    └── docker-compose.yml
```

## Parcours conseillé

| Étape | Document |
|---|---|
| 1 | [Comprendre Coolify](docs/01-comprendre-coolify.md) |
| 2 | [Choisir et préparer le VPS](docs/02-choisir-et-preparer-le-vps.md) |
| 3 | [Installer Coolify](docs/03-installer-coolify.md) |
| 4 | [Domaine, DNS, HTTPS et sécurité](docs/04-domaine-dns-https-securite.md) |
| 5 | [Déployer une application depuis Git](docs/05-deployer-une-application.md) |
| 6 | [Docker Compose et bases de données](docs/06-docker-compose-base-de-donnees.md) |
| 7 | [Sauvegardes et maintenance](docs/07-sauvegardes-maintenance.md) |
| 8 | [Dépannage](docs/08-depannage.md) |

## Prérequis

- Un VPS Linux avec accès SSH et privilèges administrateur.
- Un nom de domaine (facultatif pour le premier test, recommandé en production).
- Un compte GitHub/GitLab si le code est hébergé dans un dépôt Git.
- Des notions de terminal, Docker et variables d'environnement.

La documentation officielle indique comme minimum pour l'instance Coolify **2 cœurs CPU, 2 Go de RAM et 10 Go d'espace disque**. Ce minimum ne représente pas les ressources nécessaires à tes applications. Prévois davantage de RAM, de CPU et de stockage selon les builds, bases de données, volumes et le trafic.

## Installation rapide (résumé)

Sur un VPS Linux compatible, fraîchement installé, connecte-toi en SSH puis passe en root :

```bash
ssh utilisateur@IP_DU_VPS
sudo -i
```

Lance ensuite le script officiel d'installation :

```bash
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
```

Attends la fin du script et suis les instructions affichées. Le tableau de bord est généralement accessible sur :

```text
http://IP_DU_VPS:8000
```

Crée immédiatement le compte administrateur. Ne laisse pas le tableau de bord exposé sans compte protégé.

**Important :** cette commande exécute un script téléchargé depuis Internet avec les privilèges root. Lis la documentation officielle, vérifie le domaine de téléchargement et comprends cette implication avant de l'exécuter.

## Images explicatives

- [Architecture Coolify](docs/images/architecture-coolify.svg)
- [Flux de déploiement Git](docs/images/flux-deploiement.svg)
- [Réseau, DNS et HTTPS](docs/images/reseau-dns-https.svg)
- [Stratégie de sauvegarde](docs/images/strategie-sauvegarde.svg)

## Liens officiels

- [Documentation Coolify](https://coolify.io/docs)
- [Installation self-hosted](https://coolify.io/docs/start-with-self-hosted)
- [Comment fonctionne Coolify](https://coolify.io/docs/core/how-coolify-works)
- [Pare-feu](https://coolify.io/docs/core/infrastructure/servers/firewall)
- [Sécuriser son serveur](https://coolify.io/docs/knowledge-base/how-to/secure-your-server)
- [Docker et conteneurs](https://coolify.io/docs/core/docker-and-containers)
- [Docker Compose](https://coolify.io/docs/applications/builds/docker-compose)
- [Sauvegarder l'instance Coolify](https://coolify.io/docs/core/backup-and-recovery/instance-backup)
- [Sauvegarder les bases de données](https://coolify.io/docs/databases/backups)
- [Mettre à jour Coolify](https://coolify.io/docs/core/instance-management/update)

## Licence

Ce guide est distribué sous licence MIT. Les marques, logiciels et documentations cités restent la propriété de leurs détenteurs respectifs.
