# I. Réplication de BDD mongo primary / secondary

### 1. Installer MongoDB 3.6.23

`apt install gnupg`<br>
`wget -qO - https://www.mongodb.org/static/pgp/server-3.6.asc | sudo apt-key add -`<br>
`echo "deb [ arch=amd64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/3.6 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.6.list`<br>
`sudo apt-get update`<br>
`sudo apt-get install -y mongodb-org`<br>
`sudo apt-get install -y mongodb-org=3.6.23 mongodb-org-server=3.6.23 mongodb-org-shell=3.6.23 mongodb-org-mongos=3.6.23 mongodb-org-tools=3.6.23`<br>
`echo "mongodb-org hold" | sudo dpkg --set-selections`<br>
`echo "mongodb-org-server hold" | sudo dpkg --set-selections`<br>
`echo "mongodb-org-shell hold" | sudo dpkg --set-selections`<br>
`echo "mongodb-org-mongos hold" | sudo dpkg --set-selections`<br>
`echo "mongodb-org-tools hold" | sudo dpkg --set-selections`<br>

### 2. Configurer la réplication

`nano /etc/mongod.conf`<br>
<br>
ajouter aux lignes :<br>
<br>
`bind_Ip: 127.0.0.1`     --->    `bind_Ip: 127.0.0.1, <adresse ip de cette machine>`<br>
`#replication:`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;         --->    `replication :`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`replSetName: <nom du replication set>`<br>

Sauvegarder et quitter le fichier.

### 3. Si on installe une VM\serveur qui n'a pas OpenEDX d'installé alors écrire :    Sinon passer l'étape suivante.

`mkdir -p /data/db`<br>
`mongod --fork --logpath /var/log/mongod.log -f /etc/mongod.conf `

Si l'arbitre est sur le même serveur que le secondary alors sur le secondary il faut taper :

`mongod --fork --logpath /var/log/mongod2.log --port 27018 --replSet <nom du replication set> --bind_ip <adresse ip du secondary>`

### 4. Sur le serveur que l'on veux comme Primary :

`mongo`<br>
`rs.initiate()`<br>
`rs.add('<adresse IP du serveur secondary>')` <br>

**ATTENTION : si l'arbitre est sur le même serveur que le secondary ne pas oublié de rajouter le port :** <br> 
`rs.addArb('<adresse IP du serveur Arbitre>:27018')`<br>
`exit`<br>

### 5. Sur le/les serveur.s Secondary :

`mongo`<br>
`rs.secondaryOk()`<br>

### 6. Pour changer le nom du "replication set" (Changer le replication set) :

`systemctl stop mongod`<br>
`nano /etc/mongod.conf`<br>

Commanter les lignes :

`replication:`                                 --->  `#replication:`                     
`  replSetName: <Le nom du replication set>`   --->  `#  replSetName: <Le nom du replication set>`

Sauvegarder et quitter.<br>

`systemctl start mongod`<br>
`mongo`<br>
`use local;`<br>
`db.dropDatabase()`<br>
`exit`<br>
`systemctl stop mongod`<br>

Réouvrir le fichier /etc/mongod.conf :

`nano /etc/mongod.conf`

Décommanter les deux lignes commenter précédemment:

`#replication:`                                 --->  `replication:`                     
`#  replSetName: <Le nom du replication set>`   --->  `  replSetName: <Le nom du replication set>`

Sauvegarder et quitter.

`systemctl start mongod`


## Erreurs possibles :

Si ce message arrive quand on fait `rs.add()` il faut vérifier la version de la machine qu'on essaye d'ajouter et de la machine "primary" :

{<br>
&nbsp;&nbsp;&nbsp;&nbsp;	"ok" : 0,<br>
&nbsp;&nbsp;&nbsp;&nbsp;	"errmsg" : "Quorum check failed because not enough voting nodes responded; required 2 but only the following 1 voting nodes<br> responded: 172.16.4.129:27017; the following nodes did not respond affirmatively: 172.16.5.132:27017 failed with Server min and max wire<br> version are incompatible (7,7) with client min wire version (6,6)",<br>
&nbsp;&nbsp;&nbsp;&nbsp;	"code" : 74,<br>
&nbsp;&nbsp;&nbsp;&nbsp;	"codeName" : "NodeNotFound",<br>
&nbsp;&nbsp;&nbsp;&nbsp;	"operationTime" : Timestamp(1632902466, 1),<br>
&nbsp;&nbsp;&nbsp;&nbsp;	"$clusterTime" : {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;		"clusterTime" : Timestamp(1632902466, 1),<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;		"signature" : {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;			"hash" : BinData(0,"AAAAAAAAAAAAAAAAAAAAAAAAAAA="),<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;			"keyId" : NumberLong(0)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;		}<br>
&nbsp;&nbsp;&nbsp;&nbsp;	}<br>
}<br>

Si MongoDb ne veux pas se lancer car `Failed global initialization: FileNotOpen: Failed to open "/var/log/mongodb/mongod.log"` :

* mongod.service - MongoDB Database Server<br>
 &nbsp;&nbsp;    Loaded: loaded (/lib/systemd/system/mongod.service; enabled; vendor preset: enabled)<br>
   &nbsp;&nbsp;&nbsp;&nbsp;  Active: failed (Result: exit-code) since Wed 2021-09-29 11:31:42 UTC; 1s ago<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      Docs: https://docs.mongodb.org/manual<br>
 &nbsp;   Process: 13441 ExecStart=/usr/bin/mongod --config /etc/mongod.conf (code=exited, status=1/FAILURE)<br>
   Main PID: 13441 (code=exited, status=1/FAILURE)<br>

Sep 29 11:31:42 db-pprod-replica-koa2 systemd[1]: Started MongoDB Database Server.<br>
Sep 29 11:31:42 db-pprod-replica-koa2 mongod[13441]: 2021-09-29T11:31:42.196+0000 F CONTROL  [main] Failed global initialization:<br> FileNotOpen: Failed to open "/var/log/mongodb/mongod.log"<br>
Sep 29 11:31:42 db-pprod-replica-koa2 systemd[1]: mongod.service: Main process exited, code=exited, status=1/FAILURE<br>
Sep 29 11:31:42 db-pprod-replica-koa2 systemd[1]: mongod.service: Failed with result 'exit-code'<br>

Alors :<br>

`chown mongodb:mongodb /var/log/mongodb/mongodb.log`<br>

Après un reboot il faut taper ces commandes :<br>

`mongod --fork --logpath /var/log/mongod.log -f /etc/mongod.conf `<br>
`mongod --fork --logpath /var/log/mongod2.log --port 27018 --replSet <nom du replication set> --bind_ip <adresse ip du secondary>`<br>

Pour passer un Primary en Secondary : <br>

`mongo`<br>
`rs.stepDown()`<br>
## Pour effacer MongoDB :
`sudo apt purge mongo*`<br>
`sudo apt autoremove`

# II. Réplication de base de BDD mysql master / master

## 1. Installer mysql :

`apt-get install mysql-server mysql-client`

## 2. Configurer mysql :

**Sur serveur A et B :**

`nano /etc/mysql/mysql.conf.d/mysqld.cnf`

changer ces lignes :

`bind-address            = 127.0.0.1`<br>
`#mysqlx-bind-address    = 127.0.0.1`<br>
`#server-id              = 1`<br>
`#log_bin                = /var/log/mysql/mysql-bin.log`<br>
<br>
<br>
`bind-address            = "adresse du serveur"`<br>
`mysqlx-bind-address     = 127.0.0.1`<br>
`server-id               = (1 sur serveur A et 2 sur serveur B)`<br>
`log_bin                 = /var/log/mysql/mysql-bin.log`<br>

Sauvegarder et quitter.<br>

`systemctl restart mysql`<br>
`systemctl status mysql`<br>
`mysql`<br>
`create user '<choisir un nom pour l'utilisateur de réplication>'@'%' identified by '<choisir un mot de passe pour l'utilisateur de réplication>';`<br>
`grant replication slave on *.* to '<nom de l'utilisateur>'@'%';`

Utiliser le même nom et mot de passe d'utilisateur sur les deux serveurs.

**Sur serveur A :**

`show master status;`<br>

Noter le numéro sous 'position', et le nom sous 'File'.

**Sur serveur B :**

`stop slave;`<br>
`CHANGE MASTER TO GET_MASTER_PUBLIC_KEY=1;`<br>

Noter le nombre de Warnings.

`SET GLOBAL SQL_SLAVE_SKIP_COUNTER = <Le nombre de warnings>;`<br>
`CHANGE MASTER TO MASTER_HOST = '<adresse IP du serveur A>', MASTER_USER = '<Nom de l'utilisateur de réplication>', MASTER_PASSWORD = '<mot de passe de l'utilisateur de réplication>', MASTER_LOG_FILE = '<Nom noté du serveur A>', MASTER_LOG_POS = <numéro noté du serveur A>;`<br>
`start slave;`<br>
`show master status;`<br>

Noter le numéro sous 'position', et le nom sous 'File'.

**Sur serveur A :**

`stop slave;`<br>
`CHANGE MASTER TO GET_MASTER_PUBLIC_KEY=1;`<br>

Noter le nombre de Warnings.

`SET GLOBAL SQL_SLAVE_SKIP_COUNTER = <Le nombre de warnings>;`<br>
`CHANGE MASTER TO MASTER_HOST = '<adresse IP du serveur B>', MASTER_USER = '<Nom de l'utilisateur de réplication>', MASTER_PASSWORD = '<mot de passe de l'utilisateur de réplication>', MASTER_LOG_FILE = '<Nom noté du serveur B>', MASTER_LOG_POS = (numéro noté du serveur B);`<br>
`start slave;`<br>

## 3. Tester la réplication :

**Sur serveur A :**

`create database example;`<br>
<p>create table example.dummy (`id` varchar(10));</p><br>

**Sur serveur B :**

`show tables in example;`<br>

Si cela s'affiche comme ça tout est bon :

+----------------------------+<br>
| &nbsp;&nbsp;Tables_in_example |<br>
+----------------------------+<br>
| &nbsp;&nbsp;dummy&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|<br>
+----------------------------+<br>
1 row in set (0.00 sec)<br>

Refaire cette manip mais en commençant par le serveur B et en terminant sur le serveur A, pour tester la réplication dans l'autre sens.

## Erreurs possibles/Debugage :

**1. Si la réplication ne marche pas, écrire** `show slave status \G;` **:**

Si alors ces deux lignes s'affiche comme ça :

`Slave_IO_Running: Yes`<br>
`Slave_SQL_Running: NO`<br>

Alors :<br>

`stop slave;`<br>
`SET GLOBAL SQL_SLAVE_SKIP_COUNTER = 1;`  (=1 ou plus si nécéssaire) [nombre d'action que slave va skip]<br>
**ATTENTION : si le nombre dépasse le nécessaire alors certaines action ne se ferons pas par le slave!!!**<br>
`start slave;`<br>

**2. Si il y a des problèmes a lancer le slave** `start slave;` **avec cette erreur :**

ERROR 1201 (HY000): Could not initialize master info structure; more error messages can be found in the MySQL error log

alors essayer `reset slave;`

**3. Si lors d'installation on rencontre cette erreur :**

Errors were encountered while processing:<br>
&nbsp;&nbsp; mysql-server-8.0<br>

Alors :

pkill mysql  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;        Sur le même serveur depuis un autre terminal.
## Pour effacer MySQL :
`sudo apt purge mysql*`<br>
`sudo apt autoremove`