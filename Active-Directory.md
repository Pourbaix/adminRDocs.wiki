Dans ce labo nous allons comment configurer un Active Directory.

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

Une fois sur vcenter, faites un click droit sur la machine Esxi et rendez-vous dans modifier les paramètres.
Ensuite dans adaptateur réseau, cliquer sur la valeur actuelle puis sur parcourir.
Finallement, sélectionner le portgroup "EsxStudents" et cliquer sur OK.

<details>
<summary>Aide en image</summary>

![Sansre](https://user-images.githubusercontent.com/71372371/202741351-11aede41-5280-48a8-b094-7dcabafcbc95.png)
![Capture d’écran 2022-11-18 151352](https://user-images.githubusercontent.com/71372371/202741603-ca97261f-53f2-46fe-8383-0f453ab7dcae.png)
![Sane](https://user-images.githubusercontent.com/71372371/202744524-f64ceb92-54a6-4f16-b89a-d296e181f885.png)

</details>

## 2. Changer la configuration des deux VM Esxi pour les placer dans le VLAN n°101:

Pour changer le vlan d'une VM Esxi, il faut lancer la console web pour pouvoir modifier les paramètres de l'OS.
Pour cela cliquer sur la VM et puis sur lancer la console web.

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

Dans la barre de navigation de votre ordinateur tapper l'adresse ip de la machine Esxi à laquelle vous souhaitez vous connecter (Si aucune adresse n'est configurée, référez-vous au tuto précédent).
Vous arriverez dans sur une page d'authentification où il faut entrer le nom d'utilisateur et le mot de passe de l'Esxi.

<details>
<summary>Illustration</summary>

![San](https://user-images.githubusercontent.com/71372371/202749524-4222ef9d-d660-45f6-bc42-08736a8d06c5.png)

</details>

Une fois connecté, vous tomberez sur une nouvelle page dont l'interface peut vous être familière (Vue dans le premier chapitre sur la configuration d'Esxi).
Ici, cliquer sur "Mise en réseau" puis sur "Ajouter un groupe de ports".
Dans la fenêtre qui vient de s'ouvrir indiquer le nom du nouveaux portGroup et l'id du VLAN associé (ici ServerStudents et 103).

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

## Création d'une vm Windows Server

Pour commencer, nous allons créer une nouvelle machine virtuelle pour héberger le serveur windows.

Pour cela effectuer un clique droit sur la machine Esxi hote choisie et sélectionner: "Nouvele machine virtuelle".

Suiver la configuration habituelle:

-   Sélectionner le dossier students dans Dc-Stu,
-   Sélectionner l'hote dans lequel la machine sera hébergée,
-   Sélectionner le DataStore 5 pour le stockage
-   Pour la compatibilité, sélectionner EsXi 7.0 U2 ou ultérieur,
-   Sélectionner windows server 2022 en tant que OS invité,
-   Pour la configuration du matériel indiquer 2Go de CPU, 2Go de mémoire et 60 Go de disque dur,
-   Sélectionner le fichier ISO 'SERVER_EVAL_x64FRE_en-us.iso' dans le dossier ISO depuis la configuration lecteur CD/DVD et cocher "connecté".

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

Il est possible que au moment où vous lancez la nouvelle machine virtuelle, vous obteniez une erreur parlant de la virtualisation Intel vt-x/ept. Cette erreur vous indiquera alors que la machine n'est pas compatible avec cette technologie. Pour la résoudre rendez-vous dans la partie troubleshooting.

## Configuration de la vm Windows Server

### **A. Installation des VMWare Tools**

Premièrement nous allons activer les VMWare Tools pour faciliter l'utilisation et l'intégration avec notre VM.

Si vous ne savez pas comment les installer, rendez vous sur [**cette page du wiki**](https://github.com/Pourbaix/adminRDocs/wiki/Installer-VMWare-Tools) qui explique comment faire.

### **B. Changer le nom du serveur**

Pour respecter une bonne nomenclature, nous allons changer le nom du serveur Windwos fraichement créer en utilisant cette nommenclature: _'DC'_ + _'-'_ + _numéro de groupe_.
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

Pour que notre configuration tienne la route, il faut commencer par indiquer le bon fuseau horaire dans la machine Windows Server. Pour cela, faite un clique droit sur l'horloge de la barre d'état windows en bas à droite de l'écran. Cliquer sur "Adjust date/time" et dans la section "Time zone" indiquer "(UTC+01:00) Brussels, Copenhagen, Madrid, Paris"

<details>
<summary>Aide en images</summary>

![Capture d’écran 2022-11-26 154431](https://user-images.githubusercontent.com/71372371/204095093-a57e449c-3002-425e-8007-b13a78707a47.png)
![timezone](https://user-images.githubusercontent.com/71372371/204095098-12744e2d-8532-4fc9-9bec-d9ee43324145.png)
![Capture d’écran 2022-11-26 154943](https://user-images.githubusercontent.com/71372371/204095102-428ace86-1449-4bdd-9193-8810150314bb.png)

</details>

### **D. Configurer l'adressage du Windows Server**

Maitenant il faut configurer l'adressage de note machine virtuelle pour qu'elle puisse communiquer avec les autres vm et avoir accès à internet.

Pour cela, il faut se rendre dans le panneau de configuration windows sur la machine virtuelle. Une fois dans cette fenêtre, cliquer sur "View network status and tasks" dans la section "Network and Internet".
Dans la nouvelle page, sélectionner l'interface où il faut changer l'adresse IP. Ici, c'est la Ethernet0. Ensuite, cliquez sur properties et sélectionner "Internet Protocol Version 4" dans la liste des portocoles.
Une fois le protocole sélectionné, cliquer sur "properties" et vous pouvez maintenant configurer l'adressage IP ainsi que la default gateway et l'adresse du serveur DNS.

Une fois la configuration IP finie, vous pouvez, si vous le souhaitez, cocher la case "Validate settings upon exit", ce qui va déclencher une analyse windows du réseau pour tester la connectivité.

<details>
<summary>Aide en images</summary>

![Capture d’écran 2022-11-27 170310](https://user-images.githubusercontent.com/71372371/204150883-6a2aa704-84b2-4477-858e-64373b888853.png)
![Capture d’écran 2022-11-27 170400](https://user-images.githubusercontent.com/71372371/204150888-e0cf969b-f89e-41a1-894e-6cd7f62aea89.png)
![Capture d’écran 2022-11-27 170434](https://user-images.githubusercontent.com/71372371/204150891-c7c6d5bb-32e0-453d-9039-d36acfed70a2.png)
![Capture d’écran 2022-11-27 170450](https://user-images.githubusercontent.com/71372371/204150893-7e800541-bfdb-41cc-a902-feb159456203.png)
![Capture d’écran 2022-11-27 170509](https://user-images.githubusercontent.com/71372371/204150895-a293a331-0acf-4e95-a34f-718441e9f278.png)
![Capture d’écran 2022-11-27 170523](https://user-images.githubusercontent.com/71372371/204150897-9ab612df-ff3c-4ebd-9852-a277534b4299.png)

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

![Capture d’écran 2022-11-27 174540](https://user-images.githubusercontent.com/71372371/204150908-7b1bce6d-7456-4308-b11d-214dbfe25537.png)
![Capture d’écran 2022-11-27 174625](https://user-images.githubusercontent.com/71372371/204150911-ad558eae-576f-43bc-b466-e72b01a856d2.png)
![Capture d’écran 2022-11-27 174638](https://user-images.githubusercontent.com/71372371/204150915-8618028a-5f3a-46d8-9137-ba842cb4eacd.png)
![Capture d’écran 2022-11-27 174652](https://user-images.githubusercontent.com/71372371/204150916-a6190240-043c-4a4b-9034-51ebd8dcde16.png)
![Capture d’écran 2022-11-27 174722](https://user-images.githubusercontent.com/71372371/204150918-c5c4b2dc-8e4b-48b0-b2df-ccb23af9b3bb.png)
![Capture d’écran 2022-11-27 174827](https://user-images.githubusercontent.com/71372371/204150922-2421d7f1-1942-460e-b633-e1dec59282ba.png)
![Capture d’écran 2022-11-27 180139](https://user-images.githubusercontent.com/71372371/204150926-5b527ed7-433e-4740-a99c-257d755dbe80.png)
![Capture d’écran 2022-11-27 180152](https://user-images.githubusercontent.com/71372371/204150927-5e513298-1054-448f-9213-c79e76836944.png)


</details>

Maintenant que les rôles ont été ajoutés, il faut les configurer:

1. **Configurer Active Directory:**

Pour configurer le Domain Controller Active Directory cliquer sur le drapeau en haut à droite de l'écran puis sur le message avec le attention concernant Active Directory.

Sur la première page du popup qui vient de s'ouvrir, sélectionner "Add a new forest" et indiquer le nom pour le nouveau domaine qui va être créé.

# troubleshooting:

Activer "Exposer l'assistance matérielle à la virtualisation au SE invité" pour la VM hôte.
[A compléter]

# Sources

-   [Ajuster le fuseau horaire sous windows](http://woshub.com/how-to-set-timezone-from-command-prompt-in-windows/)

-   [Configurer Active Directory](https://petri.com/how-to-install-active-directory-in-windows-server-2019-server-manager/)
