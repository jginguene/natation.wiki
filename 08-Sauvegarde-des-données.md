##Sauvegarde des données

### 1 Sauvegarde automatique

En cas d'erreur de saisie, il est possible de revenir à un état antérieur des données.
Au Lancement de l'application, une sauvegarde de la base est automatiquement créée dans le répertoire backup/ de l'application et se nomme yyyy-mm-dd-hh_natation.db où:<br/>
* <b>yyyy</b> correspond à l'année<br/>
* <b>mm</b> correspond au numéro du mois sur 2 chiffres<br/>
* <b>dd</b> correspond au numéro du jour dans le mois sur 2 chiffres<br/>
* <b>hh</b> correspond à l'heure sur 2 chiffres<br/>

Par exemple 2016-10-12-21_natation.db est une sauvegarde effectuée au lancement de l'application le 12/10/2016 entre 21h et 22h.<br/>
Si on relance plusieurs fois l'application durant une même heure seul le premier lancement déclenche la création d'une sauvegarde automatique.<br/>
Seules les 100 dernières sauvegardes sont conservées, ensuite elles sont supprimées.

### 2 Sauvegarde manuelle

Il est également possible de créer soit même une sauvegarde en sélectionnant [![](https://github.com/jginguene/natation/blob/master/img/save-backup.png)  Sauvegarder] dans le menu Fichier:

![](https://github.com/jginguene/natation/blob/master/captures/menu.png) 

On peut alors sélectionner un fichier portant l'extension .db qui n'existe pas:<br/>
![](https://github.com/jginguene/natation/blob/master/captures/save-backup.png) 

Si l'opération s'est bien déroulée, on a alors le message de confirmation suivant qui apparait:<br/>
![](https://github.com/jginguene/natation/blob/master/captures/save-backup-confirmation.png)


### 3 Recharger une sauvegarde

En cas de mauvaise manipulation de l'application, il est ensuite possible de revenir à l'état des données
sauvegardées dans une sauvegarde automatique ou manuelle en sélectionnant [![](https://github.com/jginguene/natation/blob/master/img/load-backup.png)  Charger] dans le menu Fichier:

![](https://github.com/jginguene/natation/blob/master/captures/menu.png) 

On peut alors sélectionner un fichier portant l'extension .db qui a été précédemment créé:
![](https://github.com/jginguene/natation/blob/master/captures/load-backup.png) 

Si l'opération s'est bien déroulée, on a alors le message de confirmation suivant qui apparait:<br/>
![](https://github.com/jginguene/natation/blob/master/captures/load-backup-confirmation.png)





