Pool 

- List of objects in a pool with filter `through command lines, not in rest API`


RBD

- Qui attache une image? ==> rbd showmapped ?
- Débit par RBD? ==> statistiques ?

OSD
- Identification des disques ? ==> quel device dans quel serveur? ==> Topologie du cluster 
- Lancement à la demande des opérations de Scrub et deep-scrub sur un OSD
- Planification des opérations de Scrub et deep-scrub sur un OSD `need to use or write a scheduling system. Not included natively in ceph`
- Changer les paramètres ratio et full_ratio ?`

PG
- Affichage pour un OSD de la liste des PG qu'il protège sous forme de liste
- Afficher la liste des PG qui sont dans un état quelconque et sur quel OSD ils sont localisés
- Lancement à la demande des opérations de Scrub et deep-scrub sur un PG
- Planification des opérations de Scrub et deep-scrub sur un PG `need to use or write a scheduling system. Not included natively in ceph`
- PG repair

RGW
- interfaçage avec Keystone
- Afficher les zones en cas de zoning de RGW `through command lines, not in rest API`
- Visualisation des metadonnées des différentes zones `through command lines, not in rest API`
- Visualisation de Placement tag des différentes zones `through command lines, not in rest API`
- Gestion des ACLs au niveau bucket

RBAC
- gérer plus finement les droits d'accès sur les images RBD et pools

Evolution globale

- Envoi de mail dans Inkscope
- Adaptation continue aux évolutions de CEPH (Version et ceph-rest-api)