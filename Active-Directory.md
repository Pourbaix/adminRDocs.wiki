Dans ce labo, nous allons voir comment configurer un Active Directory.

Qu'est ce que Active Directory https://www.quest.com/solutions/active-directory/what-is-active-directory.aspx
[A compléter]

# Tâches

### Pour commencer ce labo, il nous faut d'abord procéder à une petite modification réseau.

En effet, il va falloir:

1. Ajouter les deux VM Esxi dans le nouveau portGroup EsxStudents

2. Changer la configuration des deux VM ESxi qui ont été configurées précédemment pour les placer dans le VLAN 101

3. Ajouter un nouveau portgroup "ServerStudents" dans les hôtes Esxi avec l'id de VLAN n° 103

4. Modifier leurs vswitch (vswitch0) pour autoriser les trois stratégies de sécurité

### Ensuite nous pourrons commencer la configuration de l'Active Directory

# Prérequis

Pour commencer ce labo, connectez-vous au datacenter TI avec OpenVPN (vous devez configurer puis activer OpenVPN). Cliquer [ici](https://github.com/Pourbaix/adminRDocs/wiki/Mise-en-place-du-VPN) pour en savoir plus.

Ensuite, connectez vous sur l’interface web du vCenter `https://vcenter.ephec-ti.lab`. Vous utilisez la même combinaison login/mot de passe que celle utilisée pour vous connecter au VPN.

<details>
<summary>Illustration</summary>

![image](https://user-images.githubusercontent.com/91373823/203297038-112e5f53-b68f-4b52-8f3d-bdf6fb614fca.png)
![image](https://user-images.githubusercontent.com/91373823/203298905-45d2be98-ec54-4069-94b8-b00f8e43d429.png)
![image](https://user-images.githubusercontent.com/91373823/203299113-fd7e1061-68dc-4765-aec9-df11edc37344.png)

</details>

# Quelques changements de la configuration réseau

## 1. Ajouter les deux VM Esxi dans le nouveau portGroup 'EsxStudents':

Une fois sur vcenter, faites un clique droit sur la machine Esxi et rendez vous dans modifier les paramètres.
Ensuite dans "adaptateur réseau", cliquer sur la valeur actuelle puis sur parcourir.
Finalement, sélectionner le portgroup "EsxStudents" et cliquer sur OK.

<details>
<summary>Aide en image</summary>

![Sansre](https://user-images.githubusercontent.com/71372371/202741351-11aede41-5280-48a8-b094-7dcabafcbc95.png)
![Capture d’écran 2022-11-18 151352](https://user-images.githubusercontent.com/71372371/202741603-ca97261f-53f2-46fe-8383-0f453ab7dcae.png)
![Sane](https://user-images.githubusercontent.com/71372371/202744524-f64ceb92-54a6-4f16-b89a-d296e181f885.png)

</details>

## 2. Changer la configuration des deux VM Esxi pour les placer dans le VLAN n°101:

Pour changer le vlan d'une VM Esxi, il faut lancer la console web pour pouvoir modifier les paramètres de l'OS.
Pour cela, cliquer sur la VM et puis sur "lancer la console web".

Une fois dans l'Esxi, vous pouvez entrer vos credentials et ensuite appuyer sur la touche F2 pour aller dans le menu des paramètres.
Dans ce menu, sélectionner Configure Network Management et ensuite VLAN.

<details>
<summary>Aide en image</summary>

![image](https://user-images.githubusercontent.com/71372371/202744965-bb239032-5edd-42c1-a212-3ddbc6a11f6b.png)

![Sans titre](https://user-images.githubusercontent.com/71372371/202745518-7baf0ad3-5bb2-438d-8827-2c237aab8785.png)

![Sans tit](https://user-images.githubusercontent.com/71372371/202745544-84b7f7d6-d1c0-4b62-800f-6a625d0d1165.png)

</details>

Vous pouvez maintenant indiquer le numéro du VLAN dans lequel cette VM se trouvera (ici 101).

<details>
<summary>Aide en image</summary>

![Capture d’écran 2022-11-08 173730](https://user-images.githubusercontent.com/91373823/200821117-ccc65594-ca01-4614-969e-dc63667ce3e1.png)

</details>

Appuyer ensuite sur la touche Esc pour enregistrer les changements.

## 3. Ajouter un nouveau portGroup "ServerStudents" dans les hôtes Esxi avec l'id de VLAN n° 103:

Dans la barre de navigation de votre ordinateur, taper l'adresse ip de la machine Esxi à laquelle vous souhaitez vous connecter (Si aucune adresse n'est configurée, référez-vous au tuto précédent).
Vous arriverez dans sur une page d'authentification où il faut entrer le nom d'utilisateur et le mot de passe de l'Esxi.

<details>
<summary>Illustration</summary>

![San](https://user-images.githubusercontent.com/71372371/202749524-4222ef9d-d660-45f6-bc42-08736a8d06c5.png)

</details>

Une fois connecté, vous tomberez sur une nouvelle page dont l'interface peut vous être familière (Vue dans le premier chapitre sur la configuration d'Esxi).
Ici, cliquer sur "Mise en réseau" puis sur "Ajouter un groupe de ports".
Dans la fenêtre qui vient de s'ouvrir, indiquer le nom du nouveaux portGroup et l'id du VLAN associé (ici ServerStudents et 103).

<details>
<summary>Aide en image</summary>

![Saµn](https://user-images.githubusercontent.com/71372371/202749696-b0c238b7-71ad-4de3-ae36-101ab4dc5b99.png)

![Capture d’écran 2022-11-18 154734](https://user-images.githubusercontent.com/71372371/202750840-c372958d-15c2-44ec-b6ad-a7af8884c884.png)

</details>

## 4. Modifier le vswitch (vswitch0) pour autoriser les trois stratégies de sécurité:

Toujours connecté dans l'Esxi, cliquer sur "Mise en réseau" pour déplier le menu puis cliquer sur Vswitch0.
Ensuite, cliquer sur "Modifier les paramètres".
Dans le menu des paramètres, il faut se rendre dans l'onglet "Sécurité" pour activer les trois stratégies.

<details>
<summary>Aide en image</summary>

![Saµ](https://user-images.githubusercontent.com/71372371/202751769-5b95cc3c-737e-4cf3-900a-5f176321aae2.png)

![Saloµ](https://user-images.githubusercontent.com/71372371/202751926-565b3f1c-3dd6-400e-b1f3-0db2cd7be84d.png)

</details>

Une fois toutes ces manipulations réalisées, vous êtes près à commencer la configuration de l'Active Directory

# Configuration de Active Directory

L'Active Directory est une base de donnée qui centralise les informations des utilisateurs et des ressources dans un réseau window. Pour créer notre Active Directory nous avons tout d'abord besoin d'installer un serveur windows
## Création d'une vm Windows Server

Pour commencer, nous allons créer une nouvelle machine virtuelle pour héberger le serveur windows.

Pour cela effectuer un clic droit sur la machine Esxi hôte choisie et sélectionner: "Nouvele machine virtuelle".

Suiver la configuration habituelle:

-   Sélectionner le dossier "students" dans "Dc-Stu",
-   Sélectionner l'hote dans lequel la machine sera hébergée,
-   Sélectionner le "DataStore 5" pour le stockage
-   Pour la compatibilité, sélectionner EsXi 7.0 U2 ou ultérieur,
-   Sélectionner windows server 2022 en tant que OS invité,
-   Pour la configuration du matériel indiquer 2Go de CPU, 2Go de mémoire et 60 Go de disque dur,
-   Sélectionner le fichier .ISO 'SERVER_EVAL_x64FRE_en-us.iso' dans le dossier "ISO" depuis la configuration lecteur CD/DVD et cocher "connecté".

<details>
<summary>Aide en images</summary>

![1](https://user-images.githubusercontent.com/71372371/204082934-d50449dc-8920-44ec-b69d-5f17940bd836.png)
![Capture d’écran 2022-11-25 200835](https://user-images.githubusercontent.com/71372371/204082956-293d4810-52bd-4f03-ae4a-590cbd95085b.png)
![Capture d’écran 2022-11-25 200939](https://user-images.githubusercontent.com/71372371/204082963-b910c265-742e-4102-ae9f-9d4a7cc78562.png)
![Capture d’écran 2022-11-25 201105](https://user-images.githubusercontent.com/71372371/204082999-1c1a16eb-6ca2-4392-94b6-a99022c3fefd.png)
![Capture d’écran 2022-11-25 185337](https://user-images.githubusercontent.com/71372371/204083009-47ce8abf-0bc9-427f-a068-12530298a11d.png)
![Capture d’écran 2022-11-26 110249](https://user-images.githubusercontent.com/71372371/204083151-cdbaa8bf-a91e-4978-b799-2ad718364cf2.png)
![Capture d’écran 2022-11-25 185456](https://user-images.githubusercontent.com/71372371/204083039-98282238-9728-43dd-a21b-5937cb4e0166.png)
![Capture d’écran 2022-11-25 201348](https://user-images.githubusercontent.com/71372371/204083056-aa7a515b-7c80-4535-89ed-b3c5ee955606.png)

</details>

Il est possible que au moment où vous lancez la nouvelle machine virtuelle, vous obteniez une erreur parlant de la virtualisation Intel vt-x/ept. Cette erreur vous indiquera alors que la machine n'est pas compatible avec cette technologie. Pour la résoudre **rendez-vous dans la partie troubleshooting**.

## Configuration de la vm Windows Server

### **A. Installation des VMWare Tools**

Premièrement nous allons activer les VMWare Tools pour faciliter l'utilisation et l'intégration avec notre Machine virtuelle VMWare tools va vous permettre de d'améliorer les performances de votre machine virtuelle et d'utiliser un grand nombre de fonction dans les produits vmware. pour plus d'infos veuillez vous référer à ce [lien](https://docs.vmware.com/fr/VMware-vSphere/6.0/com.vmware.vsphere.html.hostclient.doc/GUID-28C39A00-743B-4222-B697-6632E94A8E72.html#:~:text=VMware%20Tools%20est%20une%20suite,simples%20dans%20les%20produits%20VMware.)

Si vous ne savez pas comment les installer, rendez vous sur [**cette page du wiki**](https://github.com/Pourbaix/adminRDocs/wiki/Installer-VMWare-Tools) qui explique comment faire.

### **B. Changer le nom du serveur**

Pour respecter une bonne nomenclature, nous allons changer le nom du serveur Windows fraichement créé en utilisant cette nommenclature: _'DC'_ + _'-'_ + _numéro de groupe_.
Par exemple: DC-1.2

Pour changer le nom d'une machine virtuelle, rien de plus simple! Il vous suffit de faire un clique droit sur la machine et puis de cliquer sur "renommer".

Vous pouvez également changer le nom du Windows Server dans l'application "Server Manager".
Cliquer sur "Local Server" dans l'espace de gauche et ensuite cliquer sur le nom de ce serveur pour le changer.

<details>
<summary>Aide en images</summary>

![Capture d’écran 2022-11-26 153055](https://user-images.githubusercontent.com/71372371/204095072-57cd8879-26be-4d12-8428-23181bd17feb.png)
![Capture d’écran 2022-11-27 172553](https://user-images.githubusercontent.com/71372371/204146763-e1ce43c5-7f55-4ab4-a365-e91211e232b3.png)

</details>

### **C. Configuration du bon fuseau horaire**
Il est necessaire de configurer le bon fuseau horaire afin qu'il n'y est pas de décalage entre le client et le serveur ce qui risque d'intérrompre toutes les connexions à notre serveur.

Pour cela, il faut commencer par indiquer le bon fuseau horaire dans la machine Windows Server. Pour cela, faite un clic droit sur l'horloge de la barre d'état windows en bas à droite de l'écran. Cliquer sur "Adjust date/time" et dans la section "Time zone" indiquer "(UTC+01:00) Brussels, Copenhagen, Madrid, Paris"

<details>
<summary>Aide en images</summary>

![Capture d’écran 2022-11-26 154431](https://user-images.githubusercontent.com/71372371/204095093-a57e449c-3002-425e-8007-b13a78707a47.png)
![timezone](https://user-images.githubusercontent.com/71372371/204095098-12744e2d-8532-4fc9-9bec-d9ee43324145.png)
![Capture d’écran 2022-11-26 154943](https://user-images.githubusercontent.com/71372371/204095102-428ace86-1449-4bdd-9193-8810150314bb.png)

</details>

### **D. Configurer l'adressage du Windows Server**

Maitenant, il faut configurer l'adressage de note machine virtuelle pour qu'elle puisse communiquer avec les autres vm et avoir accès à internet.

Pour cela, il faut se rendre dans le panneau de configuration windows sur la machine virtuelle. Une fois dans cette fenêtre, cliquer sur "View network status and tasks" dans la section "Network and Internet".
Dans la nouvelle page, sélectionner l'interface où il faut changer l'adresse IP. Ici, c'est la Ethernet0. Ensuite, cliquez sur properties et sélectionner "Internet Protocol Version 4" dans la liste des portocoles.
Une fois le protocole sélectionné, cliquer sur "properties" et vous pouvez maintenant configurer l'adressage IP ainsi que la default gateway et l'adresse du serveur DNS.

Une fois la configuration IP finie, vous pouvez, si vous le souhaitez, cocher la case "Validate settings upon exit", ce qui va déclencher une analyse windows du réseau pour tester la connectivité.

Dans le cas où vous rencontrez des soucis avec l'adressage statique, vueillez suivre la procédure *Adressage statique* dans la partie **Troobleshooting** 
<details>
<summary>Aide en images</summary>

![Capture d’écran 2022-11-27 170310](https://user-images.githubusercontent.com/71372371/204308837-aef3e9f3-12f8-4452-abc9-13008e6f2756.png)
![Capture d’écran 2022-11-27 170400](https://user-images.githubusercontent.com/71372371/204308865-3eef65eb-3859-4594-9024-ea2f19708c1c.png)
![Capture d’écran 2022-11-27 170434](https://user-images.githubusercontent.com/71372371/204308874-00744673-5b73-4783-9cb3-1ff036f1156d.png)
![Capture d’écran 2022-11-27 170450](https://user-images.githubusercontent.com/71372371/204308885-71700453-75e5-4668-856d-852413a1930a.png)
![Capture d’écran 2022-11-27 170509](https://user-images.githubusercontent.com/71372371/204308889-466279ca-8864-49b2-aa03-c5f058b6c2b5.png)
![Capture d’écran 2022-11-27 170523](https://user-images.githubusercontent.com/71372371/204308896-26ff8f7b-01b1-43d7-808d-912567825c3a.png)

</details>

### **E. Installation et configuration des rôles et les features**

Nous allons maintenant configurer les rôles ainsi que les features qui y sont liés.

Pour accéder à la configuration des rôles et des features, rendez-vous dans l'onglet "Manage" qui se trouve en haut à droite de l'écran et cliquer sur "Add Roles and Features".
Une fenêtre va alors s'ouvrir avec une section "Before you begin". Appuyer sur next et sélectionner ensuite "Role-based or feature-based installation" et sélectionner ensuite le serveur pour lequel vous voullez installer des nouveau rôles.

Dans la section "roles", sélectionner les rôles que votre serveur doit posséder, dans ce cas-ci:

-   Active Directory Domaine Service
-   DNS Service
-   DHCP Service
-   DFS Namespace
-   DFS Replication

_Attention! Il est important d'installer les features correspondant à chaque rôles sélectionné._

Une fois les rôles désirés sélectionnés, cliquer ensuite sur next pour tous les onglets jusqu'à arriver à l'onglet "Confirmation". Ici, cliquer sur "Install".

Une fois l'installation terminée, cliquer sur "close".

<details>
<summary>Aide en images</summary>

![Capture d’écran 2022-11-27 174638](https://user-images.githubusercontent.com/71372371/204309906-f8cce836-63bc-4d0a-b3b7-68fde9e3e94b.png)
![Capture d’écran 2022-11-27 174652](https://user-images.githubusercontent.com/71372371/204309908-41b60b8c-37c7-4e31-a1d3-657169cec8f1.png)
![Capture d’écran 2022-11-27 174722](https://user-images.githubusercontent.com/71372371/204309919-85e10a1f-c9f2-4102-aa9f-645da756dfc3.png)
![Capture d’écran 2022-11-27 174827](https://user-images.githubusercontent.com/71372371/204309927-1c40105f-a31b-40e1-ac47-c828a6ae52bd.png)
![Capture d’écran 2022-11-27 180139](https://user-images.githubusercontent.com/71372371/204309930-0e612ece-4dd5-4e2b-9e16-55f891383135.png)
![Capture d’écran 2022-11-27 180152](https://user-images.githubusercontent.com/71372371/204309935-0e32e77a-2c40-4775-9148-99236091bab8.png)
![Capture d’écran 2022-11-27 174625](https://user-images.githubusercontent.com/71372371/204309896-150d786c-0f8a-4f4f-a8bc-76310a83b380.png)
![Capture d’écran 2022-11-27 174540](https://user-images.githubusercontent.com/71372371/204309887-73d53f52-dce0-4374-b87d-909d30a66305.png)

</details>

Maintenant que les rôles ont été ajoutés, il faut les configurer:

**Configurer Active Directory Domain Controller:**

Pour configurer le Domain Controller Active Directory cliquer sur le drapeau en haut à droite de l'écran puis sur le message avec le attention concernant Active Directory.

Sur la première page du popup qui vient de s'ouvrir, sélectionner "Add a new forest" et indiquer le nom pour le nouveau domaine qui va être créé.

Ensuite, après un petit temps de chargement, indiquer sur la nouvelle page le niveau fonctionel de l'AD. Ici nous avons indiquer "Windows Server 2016".
Indiquer également un mot de passe pour l' "Active Directory Restore Mode".

Après avoir cliquer sur suivant, vous arriverez sur une page avec un message d'avertissement vous disant qu'une déléguation n'a pas pu être crée car la zone parent n'a pas pu être trouvée. Ici ce n'est pas grave car on crée un nouvel arbre.

Continuer donc pour arriver sur une page ou l'on vous demande d'entrer un nom de domaine NetBIOS. Il est conseillé de laisser celui qui est mis par défaut qui est un dérivé du nom de domaine que vous avez précisé à la première étape.

Ensuite laisser les emplacements par défaut pour les trois dossiers système utilisé par Active Directory.

Après avoir cliqué sur suivant vous tomberez sur une page de résumé des options précédemments choisies. Continuer et attender la fin de la vérification. Il est possible que vous obteniez des warnings, ce qui est généralement pas un problème. Cliquer pour finir sur "Intsall" pour installer le Active Directory Domain Controller.
La machine va alors redémarer et tous sera donc installé.

Après le redémarrage, vous pouvez tester (dans l'invite de commande) si tout à été correctement installé avec les commandes `dcdiag` et `dcdiag /test:DNS`.

<details>
<summary>Aide en images</summary>

![Capture d’écran 2022-11-27 181700](https://user-images.githubusercontent.com/71372371/204311083-7b97c5be-d3f3-499f-89a8-7aa89ab9833e.png)
![Capture d’écran 2022-11-27 181736](https://user-images.githubusercontent.com/71372371/204311100-08adcaff-4cae-4edb-a32c-1673756afdba.png)
![Capture d’écran 2022-11-28 142509](https://user-images.githubusercontent.com/71372371/204311105-4068071a-1302-4ad5-9cb5-d5b14359c743.png)
![Capture d’écran 2022-11-28 143435](https://user-images.githubusercontent.com/71372371/204311110-3e34366c-241d-4491-a46e-9fc8db6fe6ac.png)
![Capture d’écran 2022-11-28 143449](https://user-images.githubusercontent.com/71372371/204311113-1d8fbdae-ab7f-43f8-82fb-6da85e9a1183.png)
![Capture d’écran 2022-11-28 143747](https://user-images.githubusercontent.com/71372371/204311117-16f8b7a5-6272-4762-91d1-5c4ad40748ee.png)
![Capture d’écran 2022-11-28 143849](https://user-images.githubusercontent.com/71372371/204311123-30208844-e2eb-48f9-9434-215773306d37.png)
![Capture d’écran 2022-11-28 144151](https://user-images.githubusercontent.com/71372371/204311128-019a5448-fa87-4d01-b20a-cccf1e703d39.png)

</details>

### **F. Ajout d'Organization Units, d'utilisateurs et de groupes**

Une Organization Units (OU) est un dossier sur l'active directory qui contiendra vos objets qui peuvent être soit des utilisateurs, soit des groupes.

Tous d'abord, pour gérer les Organization Units il faut se rendre dans la partie "Tools" en haut à droite de l'écran (Voir ScreenShot).

Une fois l'onglet déplié, cliquer sur "Active Directory User and Computers".

Une fenêtre va alors s'ouvrir et depuis celle-ci, on peut gérer différentes choses comme les Organization Units par exemple.

Cliquer sur votre domaine dans l'explorateur à gauche et ensuite créer 3 Organization Units avec comme noms:

-   Utilisateurs
-   Groupes
-   Ordinateurs

Pour les créer il vous suffit d'appuyer sur le bouton "Create a new organizational unit in the current container" qui se situe dans la barre d'action dans las partie suppérieure de la fenêtre.

<details>
<summary>Aide en images</summary>

![Capture d’écran 2022-11-28 170018](https://user-images.githubusercontent.com/71372371/204329732-862fd1c8-339a-4017-9941-7801d3c5b0f1.png)
![Capture d’écran 2022-11-28 170045](https://user-images.githubusercontent.com/71372371/204329739-d9eae3bc-e50a-4338-9954-8c51ac6e3d3f.png)

</details>

**1. Ajout d'un nouvel utilisateur:**

Nous pouvons maintenant ajouter un utilisateur dans l'OU nomée "Utilisateurs". Pour cela cliquer dessus pour rentrer à l'intérieur (Il devrait déjà y avoir d'autre "dossier" comme Users ou builtin par exemple.) puis cliquer sur 'Create a new user in the current container'. Vous devez alors entrer les informations sur ce nouvel utilisateur ainsi qu'un mot de passe.

<details>
<summary>Aide en images</summary>

![Capture d’écran 2022-11-28 170510](https://user-images.githubusercontent.com/71372371/204329779-2da980e5-b4dc-4a51-8202-57b2d5908058.png)
![Capture d’écran 2022-11-28 170539](https://user-images.githubusercontent.com/71372371/204329782-d1429f2a-0e9d-4516-8aff-ff6149452c28.png)
![Capture d’écran 2022-11-28 170605](https://user-images.githubusercontent.com/71372371/204329784-6fc4d61f-3c57-45dc-bf90-b0b27ed94595.png)

</details>

**2. Ajout d'un groupe**

Nou allons ensuite créer un groupe dans lequel nous mettrons notre utilisateur fraichement créé. Pour cela, rendez-vous dans l'Organization Unit nommée "Groupes" que vous avez créé au début du point F.

Cliquer sur le bouton "Create a new group in the current container" et une fenêntre s'ouvrira alors pour que vous puissiez introduire le nom du nouveau groupe. Quand cela est fais cliquez alors sur "OK".

<details>
<summary>Aide en images</summary>

![Capture d’écran 2022-11-28 170754](https://user-images.githubusercontent.com/71372371/204329833-d36be247-2c48-46ea-9f5c-bb6b99e2a6b5.png)
![Capture d’écran 2022-11-28 170811](https://user-images.githubusercontent.com/71372371/204329839-42082183-bd29-42e8-bb69-f411185f2079.png)

</details>

**3. Ajout de l'utilisateur dans le groupe**

Maintenant il vous suffit de faire un clique droit sur l'utilisateur et de sélectionner "Add to group..." pour indiquer le no du groupe dans lequel vous voulez placer l'utilisateur.

<details>
<summary>Aide en images</summary>

![Capture d’écran 2022-11-28 172257](https://user-images.githubusercontent.com/71372371/204329880-ee5b3f10-a290-44a2-8f0f-5353beee8a7f.png)
![Capture d’écran 2022-11-28 172329](https://user-images.githubusercontent.com/71372371/204329882-f87e6b68-6d1e-4b21-8d5c-8a1a09c5b863.png)

</details>

### **G. Ajouter une Machine Virtuelle Windows et la connecter à l'AD**

**1.Configuration IP**

Maintenant que notre utilisateur est créé et placé dans un groupe, nous allons le faire correspondre à une machine virtuelle.

Pour cela il faut donc créer une nouvelle VM _Windows_ dans le même hôte que votre Windows Server avec le DC. Dans ce cas-ci nous n'avons que des windows server à notre disposition donc note machine client en sera un aussi.

Une fois la nouvelle machine créée (créer-la de la même manière que le DC voir _Configuration Active Directory - Création d'une VM Windows Server_), il va falloir se rendre sur la machine et ajouter le serveur DC en temps que serveur DNS.

Pour cela, il faut se rendre dans les paramètres windows et dans la section "Network and Internet" et ensuite dans la zone de gauche cliquer sur Ethernet.

Vous pourrez alors entrer dans la configuration de l'interface ethernet et mettre ça configuration IP en manuel. Comme cela, vous pourrez entrer l'adresse de la machine et la Default Gateway qui correspond au serveur DC.

Vous pouvez égelement configurer l'adressage en effectuant la manoeuvre du point D (_D. Configurer l'adressage du Windows Server_).

Noublier pas également de changer le fuseau horaire sur cette nouvelle machine pour qu'il corresponde à celui du DC.

<details>
<summary>Aide en images</summary>

![Capture d’écran 2022-11-29 135730](https://user-images.githubusercontent.com/71372371/204540754-b628f201-966d-4228-991d-c3311b11349f.png)
![Capture d’écran 2022-11-29 135815](https://user-images.githubusercontent.com/71372371/204540757-03b2908a-a07d-41fb-a501-db56f54a71e0.png)
![Capture d’écran 2022-11-29 134404](https://user-images.githubusercontent.com/71372371/204540747-c683be4d-504a-4cca-ae99-abede1e54f21.png)
![Capture d’écran 2022-11-29 134455](https://user-images.githubusercontent.com/71372371/204540752-7a4ef1a6-f917-4cd1-8f2e-f5344a84bb7a.png)

</details>

**2.Connexion à l'AD**

Pour vous connecter à l'AD depuis la machine client, aller dans les paramètres et dans la partie "about" cliquer sur "Rename this PC". Ensuite, dans la fenêtre qui vient de s'ouvrir cliquer sur "Change..." et préciser le nom de votre domaine Active Directory après avoir coché l'option "Domain".
Vous devrez ensuite entrer le username et le mot de passe de l'utilisateur AD pour se connecter.

<details>
<summary>Aide en images</summary>

![Capture d’écran 2022-11-29 141451](https://user-images.githubusercontent.com/71372371/204540824-b0f169d8-0cfd-46f7-bf0e-c9706fad370b.png)
![Capture d’écran 2022-11-29 141515](https://user-images.githubusercontent.com/71372371/204540838-4f80210f-8705-4cc7-8472-909cae7320c0.png)
![Capture d’écran 2022-11-29 141543](https://user-images.githubusercontent.com/71372371/204540841-f0a247f1-226f-4489-8f9e-b915509a3162.png)

</details>

<details>
<summary>Pour finir, vous pouvez vous rendre dans le DC et vérifier que la machine a bien été ajoutée:</summary>

![Capture d’écran 2022-11-29 142948](https://user-images.githubusercontent.com/71372371/204542142-616a3db3-3b32-4d2c-b0f2-55ca38bd8323.png)

</details>

Et vous pouvez, comme sur la capture d'écran, mettre la machine dans l'OU "ordinateurs".

# Troubleshooting:

1. **Problème de compatibilité Intel vt-x/ept:**

Lors du lancement d'une machine virtuelle qui se trouve elle même dans une machine virtuelle, il se peut que quelques soucis se présentent. Ici un message d'erreur apparaitra pour vous informer que la machine n'est pas compatible avec la technologie de virtualisation "Intel vt-x/ept". Pas de panique!

Pour résoudre ce problème il faut activé une option sur la VM hôte. Pour cela rendez-vous dans les paramètres de cette dernière et dans le premier onglet nommé "Matériel Virtuel", il y'a un champ CPU. Cliquer dessus pour dérouler une vue avec une option à cocher nommée "Exposer l'assistance matérielle à la virtualisation au SE invité". Il faut cocher cette case pour résoudre le problème.

Il est important de préciser que cette case ne peut être cochée si votre VM est en marche. Veillez donc à l'arrêter avant de faire cette manipulation.

<details>
<summary>Aide en images</summary>

![Capture d’écran 2022-11-29 091326](https://user-images.githubusercontent.com/71372371/204540593-ec6bfc83-7290-4d7d-ba99-389eb53b309b.png)
![Capture d’écran 2022-11-29 091545](https://user-images.githubusercontent.com/71372371/204540605-ca671048-8cba-48d3-8fe4-bd64f7fda2d2.png)

</details>


2. **Adressage Statique:**

Commencer par ouvrir une invite de commande en mode adminstrateur

Entrez la commande suivante afin de visualiser toutes les interfaces réseau

```
netsh interface ipv4 show config
```

Une fois que vous aviez repéré l'interface que vous souhaitez modifié, entrez la commande suivante pour configurer uniquement l'ipv4 et le masque

```
netsh interface ipv4 set address name="<nom-interface>" static <ipv4> <masque-réseau>
```

Après avoir changer l'interface, il ne vous reste plus qu'à modifier les paramètre de votre interface. Allez dans les paramètre de votre interface réseau et éditer l'adressage pour ajouter la  *default gateway* et *l'ipv4 du serveur dns* qui est 10.128.3.1 dans notre cas
# Sources

-   [Ajuster le fuseau horaire sous windows](http://woshub.com/how-to-set-timezone-from-command-prompt-in-windows/)

-   [Configurer Active Directory](https://petri.com/how-to-install-active-directory-in-windows-server-2019-server-manager/)

-   [Ajouter un ordinateur dans un domaine Active DIrectory](https://smallbusiness.chron.com/add-computer-active-directory-54928.html)
