# 2. Choisir et préparer le VPS

## 2.1 Comprendre les ressources nécessaires

La documentation Coolify indique un minimum de **2 vCPU, 2 Go de RAM et 10 Go de disque** pour faire tourner l'instance Coolify. C'est un minimum pour la plateforme, pas une recommandation universelle pour héberger une boutique ou plusieurs applications.

| Usage | Point de départ à étudier |
|---|---|
| Découverte / test très léger | 2 vCPU, 2–4 Go RAM |
| Coolify + petite application | 2–4 vCPU, 4–8 Go RAM |
| Plusieurs services + PostgreSQL + Redis | 4 vCPU ou plus, 8 Go RAM ou plus |
| Builds fréquents ou médias volumineux | dimensionner CPU, RAM et SSD selon les charges |

Ces valeurs sont des repères de planification, pas des garanties. Le nombre d'utilisateurs, la taille des builds, le moteur de base de données et les fichiers stockés changent fortement les besoins.

Pense aussi à la bande passante, aux limites de trafic, aux snapshots du fournisseur, à la localisation du datacenter et au coût de renouvellement.

## 2.2 Choisir le système

Coolify fonctionne sur Linux. La documentation officielle liste notamment Debian et Ubuntu parmi les distributions supportées. Pour une première installation, privilégie une version stable et supportée, sur un VPS neuf.

Évite de mélanger plusieurs panneaux d'administration ou proxies qui tentent de contrôler les mêmes ports 80 et 443.

## 2.3 Se connecter en SSH

Depuis ton ordinateur :

```bash
ssh utilisateur@IP_DU_VPS
```

Si ton fournisseur fournit une clé privée :

```bash
ssh -i ~/.ssh/ma-cle-vps utilisateur@IP_DU_VPS
```

Vérifie le système et les ressources :

```bash
cat /etc/os-release
uname -m
nproc
free -h
df -h
```

- `nproc` affiche le nombre de CPU visibles.
- `free -h` affiche la mémoire.
- `df -h` affiche l'espace disque.

## 2.4 Mettre le système à jour

Sur Debian ou Ubuntu :

```bash
sudo apt update
sudo apt upgrade -y
sudo reboot
```

Reconnecte-toi après le redémarrage.

## 2.5 Créer et protéger l'accès SSH

Utilise de préférence une clé SSH plutôt qu'un mot de passe faible. Sur ton ordinateur local, tu peux créer une clé :

```bash
ssh-keygen -t ed25519 -C "cle-vps"
```

Ajoute ensuite la clé publique à ton VPS via le mécanisme fourni par ton hébergeur ou `ssh-copy-id` :

```bash
ssh-copy-id utilisateur@IP_DU_VPS
```

Avant de désactiver l'authentification par mot de passe, ouvre une deuxième session SSH et vérifie que la connexion par clé fonctionne. Une mauvaise configuration peut te bloquer hors du serveur.

## 2.6 Vérifier les conflits

Avant d'installer Coolify, vérifie si un autre service utilise déjà les ports web :

```bash
sudo ss -tulpn
```

Vérifie aussi si Docker est déjà installé :

```bash
docker --version
docker compose version
```

Un VPS fraîchement installé est préférable. Si tu as déjà Docker, un proxy inverse ou des applications en production, sauvegarde et vérifie les ports et réseaux avant de continuer.
