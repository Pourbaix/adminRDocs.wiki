# Découverte de VCenter avec installation de machines virtuelles ESXi.

## 1. Se connecter à OpenVPN:

Pour avoir accès à Vcenter et au datacenter, nous devons nous connecter à OpenVPN vous pouvez retrouver la procédure d'installation du VPN [ici](https://github.com/Pourbaix/adminRDocs/wiki/Mise-en-place-du-VPN):

![image](https://user-images.githubusercontent.com/71372371/195975877-2f7467f1-9e7d-4ebb-b163-933355cb0865.png)

Une fois la connexion établie nous pouvons nous rendre sur la page "https://vcenter.ephec-ti.lab" pour commencer la découverte de VCenter et entrez les mêmes informations d'authentification qui sont sur votre VPN pour pouvoir acceder à Vcenter.

## 2. Création des VMs dans VCenter:

Nous allons maintenant créer 2 VMs ESXi.

Pour cela cliquer sur DCstu et sur nouvelle machine virtuelle:

![image](https://user-images.githubusercontent.com/71372371/195976012-9d509472-0ecf-400c-91ad-56fd3f6e1a54.png)

Nous allons ensuite paramétrer cette nouvelle machine:

- Commencer par choisir l'option créer une machine virtuelle et cliquer sur suivant:

![image](https://user-images.githubusercontent.com/71372371/195976264-ca515128-2bc5-4967-9c60-18eacaa795ec.png)

- Puis, nommé la et choisisser l'emplacement Students qui se trouve dans Labo Stu:

![image](https://user-images.githubusercontent.com/71372371/195976273-ee0ed1a6-3459-45f9-9a4f-a37d18ad095b.png)

- Ensuite, choisisser la ressource de calcul pour la nouvelle VM. Dans ce cas si, nous pouvons choisir n'importe quel machine dans Infra Stu.

![image](https://user-images.githubusercontent.com/71372371/195976364-a31925ef-cbf6-414e-a8e6-233e2b7a8d33.png)

- Continuons en choisissant l'espace de stockage pour notre VM. Nous allons ici choisir l'espace "vsanDatastore":

![image](https://user-images.githubusercontent.com/71372371/195976555-ade877f1-72ba-4a58-8848-1f740a20b64c.png)

- Ensuite on choisi la compatibilité "ESXi 7.0 ou ultérieur":

![image](https://user-images.githubusercontent.com/71372371/195976604-e7cfb48e-0deb-4534-8cdd-3eb1e6c44ad7.png)

- Maintenant il va falloir choisir l'OS de la machine virtuelle que nous somme en train de créer. Pour cela rendez-vous dans la catégorie "Autre", puis choisisser la version du système "ESXi 7.0 ou ultérieur".

![image](https://user-images.githubusercontent.com/71372371/195976675-46cfdb8a-d898-42b8-bf74-38a2bec72a34.png)

- Poursuivons avec la sélection du matériel virtuel de la nouvelle VM. Choisisser 4 Coeur et 4Go de mémoire. Attention, il faut bien cocher la box "connecter" à coté du champ lecteur CD/DVD.

![image](https://user-images.githubusercontent.com/71372371/195976860-ba540e6c-a341-4fab-bc1e-f2be22dfbd29.png)

- Il faut également, toujours dans la section 7, choisir l'ISO en sélectionnant "Fichier ISO banque de données" pour le champ lecteur CD/DVD. Une fenêtre va ensuite s'ouvrir et vous devez vous rendre dans vsanDatastore puis dans ISO et sélectionner l'iso "VMWare VMVisor Installer".

![image](https://user-images.githubusercontent.com/71372371/195976926-ffcaa801-77fd-4165-9984-985d3f46dca6.png)

![image](https://user-images.githubusercontent.com/71372371/195976936-55de4e13-8cd3-43c3-865c-0809f9ea990b.png)

- Ensuite, il nous faut créer un nouveau cluster pour mettre les esx en réseau. Pour cela on clique droit sur 'DCStu' et ensuite cliquer sur 'Créer un nouveau cluster'.

![admin2](https://user-images.githubusercontent.com/71372371/197778643-a55187d5-0621-4f12-acdc-ba249701ed5e.PNG)

- Dans les paramètres, indiquer le nom et activer le 'VSphere DRS' et le 'VSphere HA'.

![admin1](https://user-images.githubusercontent.com/71372371/197778634-56fe175a-b892-4d15-849b-4d4ba362f343.PNG)

![admin3](https://user-images.githubusercontent.com/71372371/197778671-e06a25c6-3a13-4a39-8d94-4deb40381e36.PNG)

Sur l'écran de détails cliquer sur terminer.

![admin4](https://user-images.githubusercontent.com/71372371/197778687-0a123d3c-68ee-46fc-b068-1f21f74e3b91.PNG)

Une fois le cluster créé, il faut ajouter les VMs créées précédemment dans ce dernier.
Cependant, avant de pouvoir les mettres dans le cluster, il faut leurs attribuer une adresse ip.

Une fois l'adresse attribuée on peut ajouter les machine au cluster:

![admin7](https://user-images.githubusercontent.com/71372371/197790547-b4550ef6-921e-43b8-9080-c9fc600ff252.PNG)

![admin6](https://user-images.githubusercontent.com/71372371/197790363-d0273bb1-3eec-4fc3-9d1f-75e1bcca8066.PNG)

![admin8](https://user-images.githubusercontent.com/71372371/197790635-66f28305-d921-4316-98bf-c8095adccb53.PNG)

## Questions:

- Quelle est la différence entre le clone de machines et les templates dans vcenter?
  Pourquoi les templates n'ont pas été utilisé dans ce cas

Le template agit comme une image de référence pour une machine virtuelle avec les configurations prédéfinies selon les normes de votre organisation.
Le clonage d'une machine virtuelle crée une copie exacte de la machine virtuelle avec la même configuration et le logiciel installé sans effectuer de paramètres supplémentaires.

- Qu'est ce que les fonctionnalités DRS et HA que vous avez activé. Ces deux
  fonctions dépendent de vMotion, de quoi s'agit il?

DRS (Distributed Resource Scheduler) et HA (High Availability) sont deux fonctionnalités de gestion de la virtualisation de serveurs proposées par VMware. DRS permet de répartir de manière dynamique les charges de travail sur les différents serveurs physiques du cluster, tandis que HA permet de mettre en place une haute disponibilité des machines virtuelles en cas de panne d'un serveur physique.

vMotion est une technologie qui permet de déplacer des machines virtuelles d'un serveur physique à un autre, sans interruption de service. Cette technologie est utilisée par DRS et HA pour atteindre leurs objectifs respectifs. Par exemple, DRS peut utiliser vMotion pour déplacer une machine virtuelle d'un serveur surchargé vers un serveur moins chargé, tandis que HA peut utiliser vMotion pour déplacer rapidement une machine virtuelle sur un serveur de secours en cas de panne d'un serveur principal.
