Dans cette documentation nous allons créer des Lun iSCSI, Monter les Lun dans les hôtes ESX configuré précédemment et configurer un datastore en utilisant ce nouveau disque.

Pour rappel, les Lun iSCSI sont des unités d'identification d'un espace de stockage présenté par un ou plusieurs serveurs [[1]](https://github.com/Pourbaix/adminRDocs/wiki/vCenter-clusters-et-iSCSi#bibliographie) , il est souvent employé pour désigner l'espace de stockage.
# I. Authentification sur l'interface web du TrueNAS

## 1. Activez votre VPN

Pour vous connecter au TrueNAS vous devez tout d'abord activer votre VPN. Si vous n'avez pas encore de VPN actif veuillez suivre cette [procedure](https://github.com/Pourbaix/adminRDocs/wiki/Mise-en-place-du-VPN) d'installation.

## 2. Connectez vous sur le TrueNAS

Rendez-vous sur la plateforme du [TrueNAS](https://truenas.ephec-ti.labo) et connectez-vous avec les informations d'identification fournies par les professeurs.

*Il est probable que lorsque vous allez ouvrir la page dans votre navigateur, celle-ci vous indique que votre connexion n'est pas privée ! Veuillez accepter quand même et continuer sur le site qui est marqué comme dangereux*.
<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/91373823/194573109-c8ac5617-5c23-4cd7-bef4-7997105ca0ea.png)

</details>

# II. Création de votre volume

## 1. Ajoutez un nouveau Zvol

Un volume ZFS (Zvol) est un jeu de données qui représente un périphérique bloc. Ceux-ci sont nécessaires lors de la configuration d'un partage iSCSI.

Dans la barre latérale gauche de l'interface, allez dans <b>Storage</b> puis dans <b>Pool</b>. Cliquez sur les ⁝ (3 points à gauche du San Students) et faites **add Zvol** pour créer un nouveau Zvol.

<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201514574-fac0b91a-e3d0-4695-b15b-82c202bc7846.png)

</details>

## 2. Paramétrez votre Zvol

Vous vous retrouverez sur l'interface de configuration de votre Zvol. Configurer le **nom** et la **taille** du volume tel qu'indiqué sur l'illustration et conserver les autres paramètres par défaut.

<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201515383-309b581f-4ef5-4ce8-a2b5-3d00647037ab.png)

</details>

# III. Configurez et liez vos paramètre d'authentification CHAP

CHAP une méthode d'authentification qui utilise un secret partagé et une authentification à trois voies pour déterminer si un système est autorisé à accéder au périphérique de stockage et pour confirmer périodiquement que la session n'a pas été piratée par un autre système. Dans iSCSI, l'initiateur (client) effectue l'authentification CHAP [[2]](https://github.com/Pourbaix/adminRDocs/wiki/vCenter-clusters-et-iSCSi#bibliographie).

## 1. Créez un nouveau groupe d'authentification

- Toujours sur la barre latérale gauche, allez dans la partie **Sharing** puis dans **Block Shares (iSCSI)**.
- Allez dans l'onglet **Authorized Access** comme indiqué dans l'illustration ci-dessous et ajoutez une nouveau groupe.
<details>
<summary>Illustration 1</summary>

![image](https://user-images.githubusercontent.com/74672498/201516386-0eb53af9-f305-4a40-b054-9fcad3574329.png)

</details>

- Entrez les informations de votre groupe (ID, user , password) comme indiquez sur l'illustration ci-dessous et laissez les champs Peer User vide.
<details>
<summary>Illustration 2</summary>

![image](https://user-images.githubusercontent.com/74672498/201516565-a6344d12-7643-401b-a16b-e734f3df2997.png)

</details>

## 2. Liez les paramètres d'authentification à votre groupe

Le target va nous permettre de lier notre volume précedemment crée aux paramètres d'authentification CHAP

- Allez dans l'onglet **Targets** comme indiqué dans l'illustration et ajoutez un nouveau target qui va être relié par la suite au Zvol
<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201516919-083ab405-bc90-4e3a-878c-24a70d9baefa.png)

</details>

> Configurez votre target et reliez le au groupe comme indiquez sur l'illustration
- Choisissez votre **target name**
- Mettez le **Group ID** sur celui dans lequel vous avez placez votre groupe 
- choisissez la méthode d'authentification **CHAP**
- Pour l'initiator Group ID choisissez **(ALL Initiators Allowed)** et l'authentification group number sera votre groupe précedemment crée

<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201517206-a09ac99f-ad2e-4d82-847a-c114b8673f65.png)

</details>

# IV. Liez votre volume au paramètre d'authentification

## 1. Partagez votre volume Zvol 

- Allez dans l'onglet **Extends** toujours dans la partie Sharing comme indiquée dans l'illustration et ajoutez votre volume. Tandis que les targets iSCSI fournissent un accès virtuel aux ressources sur le système TrueNAS. Les extends sont utilisées pour définir les ressources à partager avec les clients[[3]](https://github.com/Pourbaix/adminRDocs/wiki/vCenter-clusters-et-iSCSi#bibliographie)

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

## 2. Liez votre volume Zvol aux paramètres d'authentification via le target

- Allez dans l'onglet **Associated Targets** toujours dans la partie **Sharing** comme indiquée dans l'illustration et ajoutez votre volume

<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201518469-d529c687-9fd4-4192-b0aa-9bb51b921204.png)

</details>

- Liez maintenant votre target à votre extend crée précedemment comme indiqué dans l'illustration . 
<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201518807-457caf35-3258-4883-a8d9-883255f817f4.png)

</details>

Maintenant que nous avons terminé la configuration de notre Lun iSCSI dans l'interface du TrueNAS, nous allons monter ce Lun dans l'ESX et configurer un datastore en utilisant ce nouveau Lun

# V. Montez vos Lun dans chacun des hôtes de l'ESX 

## 1. Connectez vous à l'interface web du vCenter

Rendez vous sur la page de connexion de [vcenter](https://vcenter.ephec-ti.lab/#) et entrez les mêmes informations d'authentification qu'on vous a fourni pour le VPN

*Il est probable que lorsque vous allez ouvrir la page dans votre navigateur, celle-ci vous indique que la connexion n'est pas privée ! Veuillez accepter quand-même et continuer sur le site qui est marqué comme dangereux*.
<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/91373823/194573109-c8ac5617-5c23-4cd7-bef4-7997105ca0ea.png)

</details>

## 2. Montez le Lun sur les hôtes

> Ajoutez un nouvel adaptateur iSCSI sur votre hôte comme indiquez dans l'illustration
- Dans votre cluster choisissez l'hôte sur lequel vous voulez ajouter votre le Lun
- Puis dans l'onglet **Configure** choisissez **Storage adaptater** et vous faites **ADD SOFTWARE ADAPTER** puis **Add iSCSI adapter** comme indiqué dans l'illustration
<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201522078-30433dd8-d5fc-49e4-a9d1-f0d64a0e323e.png)

</details>

> Editez la méthode d'authentification de cette adaptateur
-  Selectionner l'adaptateur iSCSI que vous venez d'ajouter et rendez vous dans l'onglet **Properties**
- Editez la méthode d'authentification : choisissez Use unidirectional CHAP et entrez la combinaison usr/pwd configuré dans le TrueNAS dans la partie **Authorized Access**
<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201522544-7266e35f-9a6e-40d8-9e4f-d3bc7eb72603.png)
![image](https://user-images.githubusercontent.com/74672498/201522740-91c7b2bf-476f-4d9f-9ac9-5fc5a82276d3.png)

</details>

> Ajoutez le serveur TrueNAS à votre adaptateur
- Allez dans l'onglet **Dynamic discovery** 
- Ajoutez les informations d'authentification du serveur TrueNAS qui vous avait été fourni

<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201523320-e7081c89-2344-4278-be6e-f9897939469d.png)
![image](https://user-images.githubusercontent.com/74672498/201523399-d9b3c8d4-88b3-4ff9-8e78-aa5405660525.png)

</details>

> Vérifiez si les devices apparaissent dans la partie **device** sinon veuillez rescanner les adaptateurs
<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201540246-be608ce1-ddef-4e7a-a6f9-e35c98db1899.png)

</details>

## 3. Créez et configurez un nouveau datastore

> Créez votre nouveau datastore dans la partie storage

<details>
<summary>Faite un clic droit sur votre hôte et choisissez <b>Storage</b> puis <b>Nouveau Datastore<b></summary>

![image](https://user-images.githubusercontent.com/74672498/201540771-6cf13adf-4292-42b5-bb41-8ddc1180f648.png)

</details>

> Configurez votre Datastore

<details>
<summary>Choisissez <b> VMFS </b>comme type de votre datastore</summary>

![image](https://user-images.githubusercontent.com/74672498/201540940-93743559-3ac4-4b27-a1fa-7d60874afcc1.png)

</details>

<details>
<summary> Choisissez votre <b>Lun ID</b> qui a été crée dans le TrueNAS</summary>

![image](https://user-images.githubusercontent.com/74672498/201540960-60f8377a-9680-4c2c-8118-2c5f88e59423.png)

</details>

<details>
<summary> Gardez les options suivantes par défaut : <b>La version de VMFS</b>, et les <b>partitions de configuration du datastore</b></summary>

![image](https://user-images.githubusercontent.com/74672498/201541343-c24bf697-b32c-413b-84d0-cc59b6ffc5e7.png)

![image](https://user-images.githubusercontent.com/74672498/201541385-54ae6d9e-f9a2-4c4f-8283-4169324500b5.png)

![image](https://user-images.githubusercontent.com/74672498/201541427-5ed6d65d-f4aa-4156-99cc-4eea3aa2cd2e.png)

</details>

## 3. Configurez vMotion sur vos hôtes

vMotion permet une migration à chaud sans interruption de service des charges de travail d’un serveur à un autre, de manière à ce que vos utilisateurs puissent continuer à accéder aux systèmes dont ils ont besoin pour rester productifs. [[4]]()

- Allez dans la partie **configure** et faites **Editez** sur le VMkernel Adaptater qui est présent comme indiqué dans l'illustration

<details>
<summary> Choisissez votre <b>Lun ID</b> qui a été crée dans le TrueNAS</summary>

![image](https://user-images.githubusercontent.com/74672498/201541998-f4c8209d-3acd-4b21-b780-db658d261695.png)

</details>

- Cochez la case vMotion dans le menu proposé
<details>
<summary> Choisissez votre <b>Lun ID</b> qui a été crée dans le TrueNAS</summary>

![image](https://user-images.githubusercontent.com/74672498/201542084-288ce383-7799-4485-be20-aa59f2393c9e.png)

</details>

# V. Configurez une machine virtuelle dans l'hôte configuré

## 1. Créez une machine virtuelle sur un de vos hôtes 

> Dimensionnez et créez votre machine virtuelle dans votre hôte
 
<details>
<summary>Faites un clic droit sur votre hôte et choisissez creez une nouvelle machine virtuelle</summary>

![image](https://user-images.githubusercontent.com/74672498/201542500-ade6de67-9652-4ebf-93b8-51297ba3129e.png)

</details>

<details>
<summary> Choisissez le dossier dans lequel votre hôte se trouve comme indiqué dans l'illustration </summary>

![image](https://user-images.githubusercontent.com/74672498/201543347-819e1134-91d2-4ce6-9ee4-9e68a78140f6.png)

</details>

<details>
<summary>Sélectionnez votre hôte afin de retrouver votre datastore configuré</summary>

![image](https://user-images.githubusercontent.com/74672498/201543451-f4fb77f7-52b7-4059-9168-9d4db89752a8.png)

</details>
<details>
<summary>Sélectionnez votre le datastore</summary>

![image](https://user-images.githubusercontent.com/74672498/201543547-88532706-410c-4fe0-aa9c-cf246327edd8.png)

</details>
<details>
<summary>Choisissez votre os pour créer la machine virtuelle </summary>

![image](https://user-images.githubusercontent.com/74672498/201543662-332e9be5-d14c-49a8-8b1d-1f96a6e0da89.png)

</details>

<details>
<summary>Sélectionnez l'iso dans le dossier ISO au niveau de votre datastore comme indiqué dans l'illustration</summary>

![image](https://user-images.githubusercontent.com/74672498/201543995-48faab3a-ad15-4961-883b-521ed8aa7aee.png)

</details>

## 1. Migrez votre machine vers l'hôte 

<details>
<summary> Faites un clic droit sur votre hôte et choisissez <b>Migrer</b> </summary>

![image](https://user-images.githubusercontent.com/74672498/201544170-b2d2eb28-df12-4ce1-adfc-cd4bc067c8df.png)

</details>

<details>
<summary> Sélectionnez <i><b>Change compute resource only</b><i>  </summary>

![image](https://user-images.githubusercontent.com/74672498/201544402-29cfb865-f6ce-462c-8b58-91aeccc6d7a1.png)

</details>

<details>
<summary>Choisissez votre hôte dans la partie <i><b>compute ressource<b><i>  </summary>

![image](https://user-images.githubusercontent.com/74672498/201544608-cea5cd70-f2a9-4a56-86b4-77284b60da04.png)

</details>
<details>
<summary>Gardez les options suivantes par défaut comme indiqué sur les illustrations</summary>

![image](https://user-images.githubusercontent.com/74672498/201544671-2c8ab66d-170c-41e4-81ed-85a5571bae6c.png)

</details>

## Bibliographie

1: "_Qu'est-ce qu'un Lun iSCSI?_", wikipedia.org, https://fr.wikipedia.org/wiki/Logical_Unit_Number#.*Résumé : Description d'un lun iSCSI*

2: "_Méthode d'authentification CHAP?_", www.truenas.com, https://www.truenas.com/docs/files/TrueNAS-11.3-U5-User-Guide.pdf. (consulté la section 11.2 Block(iSCSI))*Résumé : Guide d'utilisation du TrueNAS*

3: "_Qu'est ce qu'un extend?_", www.truenas.com, https://www.truenas.com/docs/files/TrueNAS-11.3-U5-User-Guide.pdf. (consulté la section 11.2.7 Block(iSCSI))*Résumé : Guide d'utilisation du TrueNAS*

4: "_Qu'est ce qu'un vMotion?_", www.vmware.com, https://www.vmware.com/fr/products/vsphere/vmotion.html. 
*Résumé : Explication de la technologie vMotion*