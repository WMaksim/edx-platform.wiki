# Installation et configuration de GlusterFS
## 1. Installer GlusterFS
`apt install glusterfs-server glusterfs-client`<br>
`systemctl start glusterd.service`<br>
`systemctl enable glusterd.service`<br>
## 2. Configurer la réplication entre 2 serveurs :
**Sur serveur 1 :**<br><br>
**La commande** `gluster peer probe <IP_de_serveur2>` **sert a connecter les serveurs entre eux.**<br><br>
`gluster peer probe <IP_de_serveur2>`<br><br>
**La commande** `gluster volume create <Nom_du_volume> replica 2 ...` **créer le volume de réplication.**<br><br>
`gluster volume create <Nom_du_volume> replica 2 <IP_de_serveur1>:/<Chemin_du_dossier_de_réplication_serveur> <IP_de_serveur2>:/<Chemin_du_dossier_de_réplication_serveur> force`<br>
`gluster volume start <Nom_du_volume>`<br><br>
**La commande** `mount -t glusterfs ...` **est là pour monter le volume. Le** `<chemin_du_dossier_a_répliquer>` **est le chemin vers le dossier qui sera répliqué.**<br><br>
**ATTENTION : le dossier répliqué perdras toute ses données une fois la commande** `mount` **effectué !!!**<br><br>
`mount -t glusterfs <IP_de_koa-pprod-1>:/<nom_du_volume> <chemin_du_dossier_a_répliquer>`<br><br>
**Sur serveur 2 :**<br><br>
`mount -t glusterfs <IP_de_
serveur2>:/<nom_du_volume> <chemin_du_dossier_a_répliquer>`
### Exemple :
**IP de Serveur 1 : `172.16.4.129`**<br>
**IP de Serveur 2 : `172.16.4.130`**<br><br>
**Sur serveur 1:**<br>
<br>
`gluster peer probe 172.16.4.130`<br>
`gluster volume create edx-themes replica 2 172.16.4.129:/glustered-data 172.16.4.130:/glustered-data force`<br>
`gluster volume start edx-themes`<br><br>
**Si le volume a bien été créer la commande** `gluster volume status` **devrait afficher :**<br><br>
<a>root@koa-pprod-1:~# gluster volume status<br>
Status of volume: edx-themes<br>
Gluster process&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TCP Port&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RDMA Port&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Online&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Pid<br>
-----------------------------------------------------------------------------------------------------------------------<br>
Brick 172.16.4.129:/glustered-data&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;49152&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Y&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1131 <br>
Brick 172.16.4.130:/glustered-data&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;49152&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Y&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;966  <br>
Self-heal Daemon on localhost&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;N/A&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;N/A&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Y&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1183 <br>
Self-heal Daemon on 172.16.4.130&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;N/A&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;N/A&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Y&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1002 <br>
Task Status of Volume edx-themes<br>
-----------------------------------------------------------------------------------------------------------------------<br>
There are no active volume tasks<br><br></a>
`mount -t glusterfs 172.16.4.129:/edx-themes /edx/app/edxapp/edx-themes`<br>
## 3. Configurer la réplication entre 3 serveurs :
**Sur serveur 1 :**<br><br>
`gluster peer probe <IP_de_serveur2>`<br>
`gluster peer probe <IP_de_serveur3>`<br>
`gluster volume create <Nom_du_volume> replica 3 <IP_de_serveur1>:/<Chemin_du_dossier_de_réplication_serveur> <IP_de_serveur2>:/<Chemin_du_dossier_de_réplication_serveur> <IP_de_serveur3>:/<Chemin_du_dossier_de_réplication_serveur> force`<br>
`gluster volume start <Nom_du_volume>`<br>
`mount -t glusterfs <IP_de_koa-pprod-1>:/<nom_du_volume> <chemin_du_dossier_a_répliquer>`<br><br>
**Sur serveur 2 :**<br><br>
`mount -t glusterfs <IP_de_
serveur2>:/<nom_du_volume> <chemin_du_dossier_a_répliquer>`<br><br>
**Sur serveur 3 :**<br><br>
`mount -t glusterfs <IP_de_
serveur3>:/<nom_du_volume> <chemin_du_dossier_a_répliquer>`<br>
### Exemple :
**IP de Serveur 1 : `172.16.4.129`**<br>
**IP de Serveur 2 : `172.16.4.130`**<br>
**IP de Serveur 3 : `172.16.4.131`**<br><br>
**Sur serveur 1:**<br><br>
`gluster peer probe 172.16.4.130`<br>
`gluster peer probe 172.16.4.131`<br>
`gluster volume create media replica 3 172.16.4.129:/glustered-data2 172.16.4.130:/glustered-data2 172.16.4.131:/glustered-data2 force`<br>
`gluster volume start media`<br><br>
**Si le volume a bien été créer la commande** `gluster volume status` **devrait afficher :**<br><br>
<z>root@koa-pprod-1:~# gluster volume status<br>
Status of volume: edx-themes<br>
Gluster process&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TCP Port&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RDMA Port&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Online&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Pid<br>
-----------------------------------------------------------------------------------------------------------------------<br>
Brick 172.16.4.129:/glustered-data&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;49152&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Y&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1131 <br>
Brick 172.16.4.130:/glustered-data&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;49152&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Y&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;966  <br>
Brick 172.16.4.131:/glustered-data&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;49153&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Y&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20475<br>
Self-heal Daemon on localhost&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;N/A&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;N/A&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Y&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1183 <br>
Self-heal Daemon on 172.16.4.130&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;N/A&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;N/A&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Y&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1002 <br>
Self-heal Daemon on 172.16.4.131&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;N/A&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;N/A&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Y&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20496<br>
 <br>
Task Status of Volume edx-themes<br>
-----------------------------------------------------------------------------------------------------------------------<br>
There are no active volume tasks<br><br></z>
**ATTENTION : le dossier répliqué perdras toute ses données une fois la commande** `mount` **effectué !!!**<br><br>
`mount -t glusterfs 172.16.4.129:/media /edx/var/edxapp/media`<br><br>
**Sur serveur 2 :**<br><br>
`mount -t glusterfs 172.16.4.130:/media /edx/var/edxapp/media`<br><br>
**Sur serveur 3 :**<br><br>
`mount -t glusterfs 172.16.4.131:/media /edx/var/edxapp/media`<br><br>

## Choses a savoirs :
**ATTENTION : ne pas delete le volume avant de umount sur tout les serveurs ayant ce volume monter, sinon le dossier qui n'a pas été umount auras des bugs !**<br>
<br>
**Après un reboot il faut retaper la commande** `mount -t ...` **Exemple :**<br><br>
`mount -t glusterfs 172.16.4.129:/media /edx/var/edxapp/media`<br><br>
**Exemple d'un umount avec le volume media**<br><br>
`umount -l glusterfs 172.16.4.129:/media`<br><br>
**ATTENTION : le dossier répliqué perdras toute ses données une fois la commande** `mount` **effectué !!!**<br><br>
## Pour effacer GlusterFS :
`sudo apt purge gluster*`<br>
`sudo apt autoremove`