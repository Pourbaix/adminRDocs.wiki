Dans ce labo nous allons comment configurer un Active Directory.

Qu'est ce que Active Directory https://www.quest.com/solutions/active-directory/what-is-active-directory.aspx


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
