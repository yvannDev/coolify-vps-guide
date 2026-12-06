# 7. Sauvegardes, mises à jour et maintenance

## 7.1 Trois sauvegardes différentes

Ne confonds pas ces trois périmètres :

| Élément | Ce qu'il faut sauvegarder |
|---|---|
| Instance Coolify | Configuration, projets, ressources, paramètres et historique |
| Base de données applicative | Données PostgreSQL/MySQL/etc. |
| Fichiers applicatifs | Uploads, documents, images, médias et volumes |

La sauvegarde de l'instance Coolify ne sauvegarde pas automatiquement les données des applications, bases de données ou volumes.

## 7.2 Sauvegarder l'instance Coolify

Dans l'interface self-hosted, ouvre **Settings > Backup** et configure la sauvegarde planifiée.

La documentation actuelle précise notamment :
- une sauvegarde quotidienne peut être configurée ;
- les exécutions permettent de vérifier le statut ;
- une copie peut être envoyée vers un stockage S3 compatible ;
- l'option de sauvegarde avant mise à jour peut protéger la base interne.

Conserve une copie hors du VPS. Une sauvegarde qui reste uniquement sur le serveur ne protège pas contre la perte totale de ce serveur.

## 7.3 Protéger APP_KEY

Coolify chiffre des identifiants et clés privées enregistrés dans sa base interne. La clé `APP_KEY` se trouve dans :

```text
/data/coolify/source/.env
```

Pour afficher uniquement cette ligne :

```bash
grep '^APP_KEY=' /data/coolify/source/.env
```

Conserve la valeur dans un gestionnaire de mots de passe ou un emplacement chiffré hors du serveur. Ne la publie jamais dans GitHub.

Une restauration de la base interne sans la bonne clé peut empêcher Coolify de déchiffrer les secrets sauvegardés.

## 7.4 Sauvegarder PostgreSQL

Pour une base PostgreSQL gérée comme ressource Coolify :
1. ouvre la ressource de base ;
2. va dans Backups ;
3. crée un calendrier ;
4. choisis la fréquence et la rétention ;
5. configure un stockage distant S3-compatible si disponible ;
6. vérifie le résultat des exécutions.

La sauvegarde planifiée utilise des outils adaptés au moteur, par exemple `pg_dump`. La présence d'un fichier ne suffit pas : effectue régulièrement un test de restauration sur une base temporaire.

## 7.5 Sauvegarder les fichiers

Les fichiers envoyés par les utilisateurs doivent être stockés dans un volume persistant ou un stockage objet externe (S3 compatible, par exemple). La base de données peut conserver les métadonnées et les URL, mais elle ne remplace pas le stockage des fichiers.

Pour une application qui utilise MinIO, sauvegarde les données MinIO et sa configuration selon une procédure propre à MinIO. Une copie de la base PostgreSQL seule ne sauvegarde pas les objets.

## 7.6 La règle 3-2-1

Une approche classique :
- 3 copies des données ;
- sur 2 types de supports ou systèmes distincts ;
- 1 copie hors site.

Adapte la règle à ton budget et à la criticité des données. Chiffre les sauvegardes sensibles et limite les accès.

![Stratégie de sauvegarde](images/strategie-sauvegarde.svg)

## 7.7 Mettre Coolify à jour

Avant une mise à jour :
1. crée une sauvegarde de l'instance ;
2. vérifie que la sauvegarde est accessible hors du VPS ;
3. conserve `APP_KEY` ;
4. consulte les notes de version ;
5. laisse les déploiements actifs se terminer ;
6. utilise le mécanisme de mise à jour de l'interface lorsque possible ;
7. vérifie ensuite le tableau de bord, les serveurs et les applications.

Une mise à jour de Coolify ne met pas automatiquement à jour les applications, bases de données ou services que tu gères.

Évite de lancer des scripts d'upgrade manuels sans suivre la procédure correspondant à ta version.

## 7.8 Maintenance régulière

### Chaque semaine
- vérifier les déploiements échoués ;
- consulter les logs et l'espace disque ;
- vérifier les sauvegardes ;
- appliquer les correctifs de sécurité selon le processus défini.

### Chaque mois
- tester une restauration ;
- vérifier les comptes et accès ;
- contrôler la consommation CPU/RAM/disque ;
- revoir les images Docker et dépendances obsolètes ;
- vérifier la facturation et les limites du VPS.

### Avant une opération risquée
- sauvegarder ;
- vérifier la sauvegarde ;
- documenter l'état initial ;
- prévoir une procédure de retour arrière.
