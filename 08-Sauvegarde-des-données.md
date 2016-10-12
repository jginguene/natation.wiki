##Sauvegarde des données

### 1 Sauvegarde automatique

En cas d'erreur de saisie, il est possible de revenir à un état antérieur des données.
Au Lancement de l'application, une sauvegarde de la base est automatiquement créée dans le répertoire backup et se nomme yyyy-mm-dd-hh_natation.db où:<br/>
* **yyyy **correspond à l'année<br/>
* **mm **correspond au numéro du mois sur 2 chiffres<br/>
* **dd **correspond au numéro du jour dans le mois sur 2 chiffres<br/>
* **hh **correspond à l'heure sur 2 chiffres<br/>
Par exemple 2016-10-12-21_natation.db est une sauvegarde effectué au lancement de l'application le 12/10/2016 entre 21h et 22h.<br/>
Si on relance plusieurs fois l'application durant une même heure seule le premier lancement déclenche une sauvegarde automatique.<br/>
Seules les 100 dernieres sauvegardes sont conservées, ensuite elles sont supprimées.

### 2 Sauvegarde manuelle

Il est également possible de créer soit même une sauvegarde en allant dans le menu Fichier et en sélectionnant
[![](https://github.com/jginguene/natation/blob/master/img/save-backup.png)  Sauvegarder].

On peut alors sélectionner un fichier portant l'extension .db qui n'existe pas:<br/>
![](https://github.com/jginguene/natation/blob/master/capture/save-backup.png) 

Si l'opération s'est bien déroulée, on a alors le message de confirmation suivant qui apparait:<br/>
![](https://github.com/jginguene/natation/blob/master/capture/save-backup-confirmation.png)



### 3 Recharger une sauvegarde



