superseeded by backupsystemNG 
https://github.com/jotenakis2/backupsystemNG

# BACKUPSYSTEM
Script de sauvegarde backupsystem basée sur rsync.

## Utilisation :
**sudo backupsystem [-0] [-C] [-H] [-R] [-v] [-a] [-A] [-c] [-V] [-X] [-h] [-D] [-d] [-k] [-K] [-B] [-S] [-E] [-W] [-m] [-f myfile.conf]**


## Description :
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


## Dossier de configuration :
/etc/backupsystem

## Fichiers de configuration :
- backupsystem.conf, contient les options du script tel que, par exemple, le dossier de sauvegarde SPÉCIFIQUE.
 
- exclusion-full.txt, contient la liste des dossiers et fichiers exclus de la sauvegarde COMPLÈTE.

- exclusion.txt, contient la liste des dossiers et fichiers exclus de la sauvegarde SPÉCIFIQUE.

Au premier lancement du script, il va créer des modèles des fichiers de configuration à ajuster à votre système.

## Options disponibles :
	
```
-h              : affiche l'aide,
-v              : affiche le numéro de version & quitte,
-c              : vérifie & affiche la configuration, et contrôle que toutes les commandes nécessaires sont disponibles,
-0              : détruit le log à la fin du processus (mode "nolog"),
-X              : affiche le log à la fin du processus,
-V              : mode bavard,
-m              : envoie le log par email à la fin de la sauvegarde,
		  		  nécessite l'installation et la configuration d'un logiciel smtp (comme msmtp),
-D              : supprime les sauvegardes de la machine,
-k				: supprime la sauvegarde SPÉCIFIQUE de la machine,
-K				: supprime les sauvegardes COMPLÈTE et ADDITIONNELLE de la machine,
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
## Automatisation :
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
