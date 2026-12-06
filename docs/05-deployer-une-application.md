# 5. Déployer une application depuis GitHub

## 5.1 Préparer le dépôt

Ton dépôt doit contenir le code et les fichiers nécessaires au build. Il ne doit pas contenir :
- `.env` de production ;
- mots de passe ;
- clés privées ;
- jetons d'accès ;
- dumps de bases de données contenant des données réelles.

Ajoute un `.gitignore` adapté à ton langage et à ton framework.

## 5.2 Connecter GitHub

Dans Coolify :
1. ouvre ou crée un Project ;
2. choisis un Environment, par exemple `production` ;
3. crée une nouvelle Application ;
4. sélectionne la source Git correspondante ;
5. autorise l'intégration GitHub ou configure la méthode d'accès proposée ;
6. sélectionne le dépôt et la branche ;
7. sélectionne le type de build adapté.

Les intitulés exacts peuvent varier avec la version et le mode de connexion.

## 5.3 Choisir la méthode de build

| Méthode | Quand l'utiliser |
|---|---|
| Buildpack détecté | Projet simple dont le runtime est reconnu |
| Dockerfile | Tu contrôles précisément l'image et le démarrage |
| Docker Compose | Plusieurs services qui doivent fonctionner ensemble |
| Image existante | L'image a déjà été construite et publiée dans un registre |

Pour une application Node.js, vérifie le répertoire racine, la commande de build, la commande de démarrage et le port d'écoute.

## 5.4 Port interne et domaine

Le port interne est le port sur lequel le processus écoute **dans le conteneur**. Il ne doit pas être confondu avec un port public du VPS.

Exemple :
- frontend écoute sur `3000` ;
- backend écoute sur `4000` ;
- le proxy reçoit le trafic public sur 443 et le transmet au bon conteneur.

Configure le domaine dans les paramètres réseau de la ressource. Le proxy de Coolify s'occupe du routage si le domaine et le port cible sont corrects.

## 5.5 Variables d'environnement

Exemple de variables côté backend :

```env
NODE_ENV=production
PORT=4000
DATABASE_URL=postgresql://app_user:CHANGE_ME@postgres:5432/app_db
REDIS_URL=redis://redis:6379
JWT_SECRET=GENERER_UN_SECRET_LONG
```

Ces valeurs sont illustratives. Le nom d'hôte `postgres` ou `redis` n'est valable que si les conteneurs sont sur le même réseau Docker et que les services portent ces noms.

Saisis les variables dans l'interface Coolify, pas dans le dépôt Git. Vérifie les options de disponibilité au build ou au runtime : les variables publiques du frontend peuvent être intégrées au bundle et devenir visibles aux utilisateurs.

## 5.6 Déclenchement automatique

Selon la source et la configuration, Coolify peut utiliser des webhooks pour déclencher un déploiement lorsqu'un changement arrive sur la branche suivie.

Flux typique :

![Flux de déploiement](images/flux-deploiement.svg)

1. Tu pushes un commit.
2. Le fournisseur Git notifie Coolify si le webhook est configuré.
3. Coolify récupère le code.
4. L'image est construite ou téléchargée.
5. Docker démarre/remplace le conteneur.
6. Le proxy route les requêtes vers la ressource.

Un push ne garantit pas un déploiement réussi : consulte toujours le journal de déploiement et vérifie l'application.

## 5.7 Vérifications après déploiement

- Le statut de déploiement est réussi.
- Le conteneur est démarré et sain.
- Le domaine pointe vers le bon service.
- HTTPS est valide.
- Les logs ne montrent pas d'erreurs répétées.
- Les routes principales répondent.
- Les variables de production sont correctes.
- Les données persistantes sont montées correctement.

## 5.8 Rollback

Si un déploiement casse l'application, consulte l'historique des déploiements et les options de rollback disponibles pour la ressource et la stratégie choisies. Un rollback de code ne restaure pas automatiquement une base de données modifiée par une migration. Sauvegarde la base avant toute migration risquée.
