# Installation et configuration de GlusterFS
## 1. Installer GlusterFS
`apt install glusterfs-server glusterfs-client`<br>
`systemctl start glusterd.service`<br>
`systemctl enable glusterd.service`<br>
## 2. Configurer la réplication entre 2 serveurs :
**Sur serveur 1 :**<br><br>
`gluster peer probe <IP_de_serveur2>`<br>
`gluster volume create <Nom_du_volume> replica 2 <IP_de_serveur1>:/<Chemin_du_fichier_de_réplication_serveur> <IP_de_serveur2>:/<Chemin_du_fichier_de_réplication_serveur> force`<br>
`gluster volume start <Nom_du_volume>`<br>
`mount -t glusterfs <IP_de_koa-pprod-1>:/<nom_du_volume> <chemin_du_fichier_a_répliquer>`<br><br>
**Sur serveur 2 :**<br><br>
`mount -t glusterfs <IP_de_
serveur2>:/<nom_du_volume> <chemin_du_fichier_a_répliquer>`
### Exemple :
**IP de Serveur 1 : `172.16.4.129`**<br>
**IP de Serveur 2 : `172.16.4.130`**<br><br>
**Sur serveur 1:**<br>
<br>
`gluster peer probe 172.16.4.130`<br>
`gluster volume create edx-themes replica 2 172.16.4.129:/glustered-data 172.16.4.130:/glustered-data force`<br>
`gluster volume start edx-themes`<br>
`mount -t glusterfs 172.16.4.129:/edx-themes /edx/app/edxapp/edx-themes`<br>
## 3. Configurer la réplication entre 3 serveurs :
**Sur serveur 1 :**<br><br>
`gluster peer probe <IP_de_serveur2>`<br>
`gluster peer probe <IP_de_serveur3>`<br>
`gluster volume create <Nom_du_volume> replica 3 <IP_de_serveur1>:/<Chemin_du_fichier_de_réplication_serveur> <IP_de_serveur2>:/<Chemin_du_fichier_de_réplication_serveur> <IP_de_serveur3>:/<Chemin_du_fichier_de_réplication_serveur> force`<br>
`gluster volume start <Nom_du_volume>`<br>
`mount -t glusterfs <IP_de_koa-pprod-1>:/<nom_du_volume> <chemin_du_fichier_a_répliquer>`<br><br>
**Sur serveur 2 :**<br><br>
`mount -t glusterfs <IP_de_
serveur2>:/<nom_du_volume> <chemin_du_fichier_a_répliquer>`<br><br>
**Sur serveur 3 :**<br><br>
`mount -t glusterfs <IP_de_
serveur3>:/<nom_du_volume> <chemin_du_fichier_a_répliquer>`<br>
### Exemple :
**IP de Serveur 1 : `172.16.4.129`**<br>
**IP de Serveur 2 : `172.16.4.130`**<br>
**IP de Serveur 3 : `172.16.4.131`**<br><br>
**Sur serveur 1:**<br><br>
`gluster peer probe 172.16.4.130`<br>
`gluster peer probe 172.16.4.131`<br>
`gluster volume create media replica 3 172.16.4.129:/glustered-data2 172.16.4.130:/glustered-data2 172.16.4.131:/glustered-data2 force`<br>
`gluster volume start media`<br>
`mount -t glusterfs 172.16.4.129:/media /edx/var/edxapp/media`<br><br>
**Sur serveur 2 :**<br><br>
`mount -t glusterfs 172.16.4.130:/media /edx/var/edxapp/media`<br><br>
**Sur serveur 3 :**<br><br>
`mount -t glusterfs 172.16.4.131:/media /edx/var/edxapp/media`<br><br>

## Choses a savoirs :
**ATTENTION : ne pas delete le volume avant de umount sur tout les serveurs ayant ce volume mount(é), sinon le fichier qui n'a pas été umount auras des bugs !**<br>
<br>
**Après un reboot il faut retaper la commande** `mount -t ...` **Exemple :**<br>
`mount -t glusterfs 172.16.4.129:/media /edx/var/edxapp/media`<br>