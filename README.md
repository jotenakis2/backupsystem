# Nouveautés backupsystem 1.4.0
**Inversion de 2 options :**

	-X      : affiche le log à la fin du processus,

	-V      : mode bavard.


**Modifications d'options :**

	-a      : lance une sauvegarde puis crée une archive tar.zst du dossier de sauvegarde,

	-A      : transfère l'archive existante tar.zst (pas de sauvegarde préalable) dans le cloud avec rclone.

	-R      : ajout de la restauration de la sauvegarde ADDITIONNELLE.


**Nouvelles fonctions :**

	-S		: efface les fichiers de configuration du script,

	-E		: supprime toutes les données du script (sauvegardes , restaurations, logs et fichiers de configuration),

	-W		: supprime TOUT (les données du script et le script lui-même !),

	-B		: supprime les restaurations de la machine.


**Améliorations :**

- Dans le fichier de conf, ajout d'une option de synchronisation de la sauvegarde SPÉCIFIQUE.
  Dorénavant les sauvegardes SPÉCIFIQUE et COMPLÈTE ont chacune la possibilité de procéder à une synchronisation ou pas.
	
- Ajout de l'option rsync "-i" dans les options par défaut pour ajouter plus d'informations dans les logs.
	
- Nouvel indicateur de progression (spinner).
	
- Mouvelle sauvegarde ADDITIONNELLE avec plus de données.

- Le mode RESTAURATION permet maintenant de restaurer également la sauvegarde ADDITIONNELLE (dans le dossier root du dossier de restauration).
	
- Corrections de bugs, améliorations cosmétiques diverses.

- Dorénavant le script gère automatiquement les utilisateurs déclarés sur le système (user avec un shell déclaré).
  En conséquence il n'y a plus le champ user dans le fichier de configuration.

- Nettoyage de code.



**Reste à faire :**
- Ajout d'un mode interactif qui posera toutes les questions à l'utilisateurs.

- Amélioration de la gestion des erreurs.



**En conséquence des divers changements, il faut supprimer votre fichier de configuration du script (/etc/backupsystem/backupsystem.conf et vos éventuels fichiers customisés supplémentaires) pour que le script génère un nouveau modèle compatible avec la version 1.4.**


**Contenu du nouveau fichier de configuration par défaut du script en version 1.4 :**

```
# dossier spécifique à sauvegarder
REPERTOIRE_SOURCE="/home"

# dossier de sauvegarde
REPERTOIRE_DESTINATION="/NAS/backup"

# mail où envoyer le log (optionnel)
EMAIL=""

# Mode SYNCHRONISATION (Y/N) - sauvegarde complète
# en mode synchro, les fichiers supprimés du système sont supprimés dans la sauvegarde également
DELETE="Y"

# Mode SYNCHRONISATION (Y/N) - sauvegarde spécifique
# en mode synchro, les fichiers supprimés du dossier spécifique sont supprimés dans la sauvegarde également
DELETE_HOME="N"

# options rsync pour la sauvegarde du dossier REPERTOIRE_SOURCE et pour la sauvegarde totale
RSYNC_OPTS_DIR_SOURCE="-aivz --stats"
RSYNC_OPTS_FULL="-aivzAXHS --stats"

# nice (priorité)
NICENESS="10"

# dossiers de restauration des sauvegardes
RESTORE_DIR_ROOT="/mnt/restore-root"
RESTORE_DIR_HOME="/mnt/restore-home"

#### Optionnel : mode démon rsync distant
# Y pour activer le mode démon rsync, N pour rester en mode "point de montage"
RSYNCD_ENABLED="N"
RSYNCD_IP="192.168.XXX.YYY"
RSYNCD_PORT="873"
RSYNCD_SHARE_NAME="rsyncnas"

# rclone drive
CLOUDSERVER="PCloud:"
```

---------------------------------------------------------------------------------------------------------------

# backupsystem
Script de sauvegarde backupsystem basée sur rsync.

# Utilisation :
*sudo backupsystem [-0] [-C] [-H] [-R] [-v] [-a] [-A] [-c] [-V] [-X] [-h] [-D] [-d] [-B] [-S] [-E] [-W] [-m] [-f myfile.conf]*

Copier le script, par exemple, dans /usr/local/bin et rendez-le executable avec la commande sudo chmod +x /usr/local/bin/backupsystem.

# Description :
Ce script doit être lancé avec les privilèges du superutilisateur root (voir les commandes sudo ou su).
Il permet une sauvegarde incrémentielle COMPLÈTE de votre système (dossier racine /),
ainsi qu'une sauvegarde incrémentielle d'un dossier SPÉCIFIQUE (par exemple /home).
Une sauvegarde ADDITIONNELLE des données suivantes sera également réalisée :

	- les fichiers crontab,

	- la liste des paquets installés (paquets de la distribution et éventuels paquets Flatpak),

	- la liste des fichiers du système,

	- la liste des processus en cours du système,

	- la liste des services systemd du système.


Le script permet également de générer une archive compressée de la sauvegarde et de la transférer dans un cloud (rclone).

Le script peut effectuer la sauvegarde sur un démon rsyncd distant ou dans un dossier (point de montage local ou distant).

Le script permet également la RESTAURATION de la sauvegarde courante (dans des points de montage locaux ou distants).


# Dossier de configuration :
/etc/backupsystem

# Fichiers de configuration :
- backupsystem.conf, contient les options du script tel que, par exemple, le dossier de sauvegarde SPÉCIFIQUE.
 
- exclusion-full.txt, contient la liste des dossiers et fichiers exclus de la sauvegarde COMPLÈTE.

- exclusion.txt, contient la liste des dossiers et fichiers exclus de la sauvegarde SPÉCIFIQUE.

Au premier lancement du script, il va créer des modèles des fichiers de configuration à ajuster à votre système.

# Options disponibles :
	
```
-h              : affiche cette aide,
-v              : affiche le numéro de version & quitte,
-c              : vérifie & affiche la configuration, et contrôle que toutes les commandes nécessaires sont disponibles,
-0              : détruit le log à la fin du processus (mode "nolog"),
-X              : affiche le log à la fin du processus,
-V              : mode bavard,
-m              : envoie le log par email à la fin de la sauvegarde,
		  			nécessite l'installation et la configuration d'un logiciel smtp (comme msmtp),
-D              : supprime les sauvegardes de la machine,
-B				: supprime les restaurations de la machine,
-d              : efface les logs de la machine,
-S				: efface les fichiers de configuration du script,
-E				: supprime toutes les données du script (sauvegardes , restaurations, logs et fichiers de configuration),
-W				: supprime TOUT (les données du script et le script lui-même !),
-a              : lance une sauvegarde puis crée une archive tar.zst du dossier de sauvegarde,
-A              : transfère l'archive existante tar.zst (pas de sauvegarde préalable) dans le cloud avec rclone,
-R              : restaure les sauvegardes COMPLÈTE, SPÉCIFIQUE et ADDITIONNELLE dans les dossiers définis,
					(point de montage local ou distant),
-C              : pour ne pas faire la sauvegarde/restauration COMPLÈTE et la sauvegarde/restauration ADDITIONNELLE,
-H              : pour ne pas faire la sauvegarde/restauration SPÉCIFIQUE,
-f myfile.conf  : pour utiliser un fichier de configuration alternatif (myfile.conf).
```
# Automatisation :
Une tâche cron peut être ajoutée pour automatiser des sauvegardes :
	
```
- Par exemple, ajouter la ligne suivante dans /etc/crontab pour une sauvegarde automatique toutes les 6 heures
	0 */6 * * * root /usr/local/bin/backupsystem

- Ou bien, pour une sauvegarde automatique mensuelle le 1er à 20h10
	(en utilisant le fichier de conf ~/myfile.conf et en envoyant le log par email)
	10 20 1 * * root /usr/local/bin/backupsystem -m -f ~/myfile.conf

- Ou bien, pour une sauvegarde SPÉCIFIQUE automatique quotidienne à minuit
	0 0 * * * root /usr/local/bin/backupsystem -C

- Ou bien, pour créer une archive "tar.zst" de la sauvegarde tous les lundis à midi (pas de sauvegarde préalable)
	0 12 * * 1 root /usr/local/bin/backupsystem -C -H -a

- Ou bien, pour sauvegarder et créer une archive "tar.zst" tous les mardis à 15h et la transférer dans le cloud
	0 15 * * 2 root /usr/local/bin/backupsystem -a -A
```
