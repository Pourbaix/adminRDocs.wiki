Dans cette documentation nous allons créez des Lun iSCSI, Montez les Lun dans les hôtes ESX configurez précedemment et configurer un datastore en utilisant ce nouveau disque 

Pour rappel, les Lun iSCSI Sont des grappe de RAID concu à partir de disques durs physiquement connectés à une machine dédiée et qui sont sur un réseau 
# I. Authentification sur l'interface web du TrueNas

## 1. Activez votre VPN

Pour vous connecter au trueNas vous avez tout devez tout d'abord activer votre VPN. Si vous n'avez pas encore de VPN actif veuillez suivre cette [procedure](https://github.com/Pourbaix/adminRDocs/wiki/Mise-en-place-du-VPN) d'installation

## 2. Connectez vous sur le TrueNas

Rendez vous sur la plateforme du [TrueNas](https://truenas.ephec-ti.labo) et connecter vous avec les informations d'identification fournies par les professeurs

*Il est probable que lorsque vous ouvrez la page dans votre navigateur, celle-ci vous indique que la connexion n'est pas privé ! Cependant, accepter quand-même et continuer sur le site qui est marqué comme dangereux*.
<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/91373823/194573109-c8ac5617-5c23-4cd7-bef4-7997105ca0ea.png)

</details>

# II. Création de votre volume

## 1. Ajoutez un nouveau Zvol

Le Zvol est un disque virtuel qui est une partie du pool
Dans la barre latérale gauche de l'interface, Allez dans <b>Storage</b> puis dans <b>Pool</b>. Cliquez sur les ⁝ à gauche du San Students et faite add Zvol pour créer un nouveau Zvol 

<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201514574-fac0b91a-e3d0-4695-b15b-82c202bc7846.png)

</details>

## 2. Paramétrez votre Zvol

Vous vous retrouverez sur l'interface de configuration de votre Zvol. Configurez le **Nom** et la **Taille** de votre volume comme indiquez dans l'illustration et laissez les autres paramètres par défaut
<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201515383-309b581f-4ef5-4ce8-a2b5-3d00647037ab.png)

</details>

# III. Configurer et lier vos paramètre d'authentification CHAP

CHAP est une méthode d'authentification qui va permettre l'authentification des machines clientes qui pourront utiliser le protocole iSCSI

## 1. Créez un nouveau groupe d'authentification

- Toujours sur la barre latérale gauche, allez dans la partie **Sharing** puis dans **Block Shares (iSCSI)** 
- Allez dans l'onglet **Authorized Access** comme indiqué dans l'illustration ci-dessous et ajoutez une nouveau groupe
<details>
<summary>Illustration 1</summary>

![image](https://user-images.githubusercontent.com/74672498/201516386-0eb53af9-f305-4a40-b054-9fcad3574329.png)

</details>

- Entrez les informations de votre groupe (ID, user , password) comme indiquez sur l'illustration ci-dessous et laissez les champs Peer User
<details>
<summary>Illustration 2</summary>

![image](https://user-images.githubusercontent.com/74672498/201516565-a6344d12-7643-401b-a16b-e734f3df2997.png)

</details>

## 2. Liez les paramètres d'authentification aux autres groupes

Le target va nous permettre de lier notre volume précedemment crée au paramètre d'authentification CHAP

- Allez dans l'onglet **Targets** comme indiqué dans l'illustration et ajoutez un nouveau target qui va être relié par la suite au Zvol
<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201516919-083ab405-bc90-4e3a-878c-24a70d9baefa.png)

</details>

> Configurez votre target et reliez le au groupe comme indiquez sur l'illustration
- Choisisser votre **target name**
- Mettez le **Group ID** sur celui dans lequel vous avez placez votre groupe 
- choisissez la méthode d'authentification **CHAP**
- L'initiator Group ID choisissez **(ALL Initiators Allowed)** et l'authentification group number sera votre groupe précedemment crée

<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201517206-a09ac99f-ad2e-4d82-847a-c114b8673f65.png)

</details>

# IV. Lier votre volume au paramètre d'authentification

## 1. Partager votre volume Zvol 

- Allez dans l'onglet **Extends** toujours dans la partie Sharing comme indiquée dans l'illustration et ajoutez votre volume

<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201517809-0eefbfba-829e-4fe2-9577-b6306d45a393.png)

</details>

> Remplissez les champs pour configurer le volume partagé comme indiquez dans l'illustration
- Choisissez le nom de votre extends

- Dans la partie **Device** choisissez votre volume(Zvol) que vous avez crée au départ

- Dans la partie Lun RPM choisissez 10000
<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201518207-e0b51018-9428-4179-87fc-35a6347bfbd8.png)

</details>

## 2. Lier votre volume Zvol au paramètre d'authentification via le target

- Allez dans l'onglet **Associated Targets** toujours dans la partie Sharing comme indiquée dans l'illustration et ajoutez votre volume

<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201518469-d529c687-9fd4-4192-b0aa-9bb51b921204.png)

</details>

- Liez maintenant votre target à votre extend crée précedemment comme indiqué dans l'illustration
<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201518807-457caf35-3258-4883-a8d9-883255f817f4.png)

</details>

Maintenant que nous avons terminer la configuration de notre Lun iSCSI dans l'interface du TrueNas, nous allons monter ce Lun dans l'ESX et configurer un datastore en utilisant ce nouveau Lun

# V. Montez vos Lun dans chacun des hôtes de l'ESX 

## 1. Connectez vous à l'interface web du vCenter

Rendez vous sur la page de connexion de [vcenter](https://vcenter.ephec-ti.lab/#) et entrez les même informations d'authentification qu'on vous a fourni pour le VPN

*Il est probable que lorsque vous ouvrez la page dans votre navigateur, celle-ci vous indique que la connexion n'est pas privé ! Cependant, accepter quand-même et continuer sur le site qui est marqué comme dangereux*.
<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/91373823/194573109-c8ac5617-5c23-4cd7-bef4-7997105ca0ea.png)

</details>

## 2. Montez le Lun sur les hôtes

> Ajouter un nouvel adaptateur iSCSI sur votre hôte comme indiquez dans l'illustration
- Dans votre cluster choisissez l'hôte sur lequel vous voulez ajouter votre le Lun
- Puis dans l'onglet **Configure** choisissez **Storage adaptater** et vous faites **ADD SOFTWARE ADAPTER** puis **Add iSCSI adapter** comme indiqué dans l'illustration
<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201522078-30433dd8-d5fc-49e4-a9d1-f0d64a0e323e.png)

</details>

> Editer la méthode d'authentification de cette adaptateur
-  Selectionner l'adaptateur iSCSI que vous venez d'ajouter et rendez vous dans l'onglet **Properties**
- Editez la méthode d'authentification : choisissez Use unidirectional CHAP et entrez la combinaison usr/pwd configuré dans le TrueNas
<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201522544-7266e35f-9a6e-40d8-9e4f-d3bc7eb72603.png)
![image](https://user-images.githubusercontent.com/74672498/201522740-91c7b2bf-476f-4d9f-9ac9-5fc5a82276d3.png)

</details>

> Ajoutez le serveur TrueNAS à votre adaptateur
-  Allez dans l'onglet **Dynamic discovery** 
- Ajoutez les informations d'authentification dU serveur TrueNAS qui vous a été fourni

<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201523320-e7081c89-2344-4278-be6e-f9897939469d.png)
![image](https://user-images.githubusercontent.com/74672498/201523399-d9b3c8d4-88b3-4ff9-8e78-aa5405660525.png)

</details>