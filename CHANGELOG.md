# Nouveautés backupsystem 1.4.3
  - ajout de l'affichage de la ligne de commande dans la bannière d'accueil principale
  - suppression des fichiers services utilisateur (généré par systemctl --user --type service list-unit-files) s'ils sont vides
  - lorsque le script pose des questions à l'utilisateur, les réponses en majuscules sont maintenant gérées (OUI=oui, OuI=oui, ouI=oui...)
  - changement arborescence de sauvegarde (maintenant $HOSTNAME/{specific,full,log})
  - ajout date et heure dans les noms de fichiers de logs (=> JourMoisAnnée:HeurehMinutes_nombrealéatoire)
  - correction bugs

# Nouveautés backupsystem 1.4.2
  - l'option -A se fait maintenant en lançant une sauvegarde préalable (rappel : -C -H pour ne pas lancer de sauvegarde)
  - ajout de l'option -k pour supprimer la sauvegarde SPÉCIFIQUE
  - ajout de l'option -K pour supprimer les sauvegardes COMPLÈTE et ADDITIONNELLE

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
- Ajout d'un mode interactif qui posera toutes les questions à l'utilisateur.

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
