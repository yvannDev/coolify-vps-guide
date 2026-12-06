# 3. Installer Coolify sur le VPS

## 3.1 Préparer la session administrateur

Connecte-toi au VPS :

```bash
ssh utilisateur@IP_DU_VPS
```

Passe en root si ton compte possède sudo :

```bash
sudo -i
```

Vérifie que tu es bien administrateur :

```bash
whoami
```

Le résultat attendu est `root`.

## 3.2 Lancer l'installation officielle

La méthode automatisée documentée par Coolify consiste à exécuter :

```bash
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
```

Le script installe et configure les composants nécessaires. Laisse le processus aller jusqu'à son terme et lis attentivement les messages affichés.

> Sécurité : cette commande télécharge un script et l'exécute avec les privilèges root. C'est une opération sensible. Vérifie toujours que l'URL correspond à la documentation officielle et consulte les instructions officielles avant l'installation.

![Étapes d'installation et de déploiement](images/flux-deploiement.svg)

## 3.3 Accéder au tableau de bord

Après installation, ouvre :

```text
http://IP_DU_VPS:8000
```

Remplace `IP_DU_VPS` par l'adresse IP publique du serveur.

Si la page ne s'ouvre pas :
1. vérifie que l'installation s'est terminée ;
2. vérifie les règles réseau du fournisseur ;
3. vérifie les ports locaux et l'état des conteneurs ;
4. consulte les logs sans supprimer de conteneur au hasard.

Commandes de diagnostic :

```bash
docker ps
docker ps -a
docker logs coolify --tail 100
```

Le nom exact d'un conteneur peut varier selon la version ; utilise `docker ps -a` pour confirmer son nom.

## 3.4 Créer le compte administrateur

Crée le premier compte immédiatement. Utilise un mot de passe unique et robuste. Active ensuite les mécanismes de sécurité disponibles, notamment l'authentification multifacteur ou les passkeys si proposés par ta version.

Ne partage jamais les identifiants administrateur dans le dépôt GitHub.

## 3.5 Comprendre le serveur local

L'installation enregistre généralement les données de Coolify sous `/data/coolify`. Le fichier de configuration sensible est notamment :

```text
/data/coolify/source/.env
```

Il contient des secrets, dont `APP_KEY`. Ne le publie jamais et ne le copie jamais dans un dépôt Git.

La documentation officielle demande de conserver `APP_KEY` en lieu sûr, séparément de la sauvegarde de la base interne Coolify. Sans cette clé, les informations chiffrées restaurées peuvent devenir illisibles.

## 3.6 Vérifier l'installation

```bash
docker ps
docker system df
df -h
free -h
```

Dans l'interface, vérifie que le serveur local est valide et que Coolify peut communiquer avec Docker.

## 3.7 Après le premier accès

- configure un domaine pour le tableau de bord ;
- configure le pare-feu ;
- limite l'accès public aux ports d'administration une fois le domaine fonctionnel ;
- configure les sauvegardes de l'instance ;
- conserve `APP_KEY` hors du VPS ;
- évite de lancer des applications qui publient des ports sans en comprendre l'exposition.
