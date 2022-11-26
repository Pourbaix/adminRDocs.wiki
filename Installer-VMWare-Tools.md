# Comment installer les VMware Tools ?

### Nous allons voir comment installer les VMWware Tools sur une machine virtuelle dans Vshpere.

### **A. Initier l'installation**

( Avant de pouvoir installer veillez à **démarer votre machine virtuelle**. )

Pour activer les VMWare Tools rendez-vous sur Vsphere et cliquer sur la Machine Windows Server.
Normalement un message s'affiche en orange vous indiquant VMWare Tools n'est pas installé sur cette machine. Dans ce message cliquer sur "Installation de VMWare Tools".

Un popup apparaitera alors à l'écran avec des explications et une description de ce que sont les VMWare Tools. Cliquer sur le bouton "Monter" pour installer ces outils.

<details>
<summary>Aide en image</summary>

![Capture d’écran 2022-11-26 141631](https://user-images.githubusercontent.com/71372371/204093558-c055bfb2-9eae-42e6-af58-32ba1d913310.png)
![Capture d’écran 2022-11-26 141653](https://user-images.githubusercontent.com/71372371/204093560-cb6e97a8-36b7-4da8-8933-c6e5c2457fa0.png)

</details>

### **B. Installer VMWare Tools dans la machine virtuelle**

Ensuite rendez-vous dans la machine virtuelle, connectez-vous et ouvrer l'explorateur de fichier windows. Vous devriez normalement voir le lecteur de DVD sur la gauche de l'explorateur. Cliquer droit dessus et sur "Auto Play". Cela va lancer le fichier d'exécution automatique et vous pourrez, dans le popup windows qui souvrira, cliquez sur "run setup64.exe".

Un installateur va alors s'ouvrir et il vous suffit de cliquer sur suivant tous le temps puis sur terminer lorsque l'insatllatino est finie.

<details>
<summary>Aide en image</summary>

![Capture d’écran 2022-11-26 142700](https://user-images.githubusercontent.com/71372371/204093627-86e26c28-006f-4e68-bc87-d3298795084e.png)
![Capture d’écran 2022-11-26 144148](https://user-images.githubusercontent.com/71372371/204093638-4d1eef50-52ee-4d7d-9de2-d36c9e8fee85.png)
![Capture d’écran 2022-11-26 144240](https://user-images.githubusercontent.com/71372371/204093643-903bfc85-2991-46f4-a449-c9a90f6c3200.png)
![Capture d’écran 2022-11-26 150619](https://user-images.githubusercontent.com/71372371/204093648-5d71626c-b397-4c32-a033-1b7a4de21d4e.png)
![Capture d’écran 2022-11-26 151431](https://user-images.githubusercontent.com/71372371/204093654-bd30a229-3261-42e3-a4b3-c3bfc6e36c43.png)

</details>

### **C. Redémarrer la machine virtuelle**

Ensuite redémarrer la machine virtuelle comme il vous l'est demandé.

<details>
<summary>Aide en image</summary>

![Capture d’écran 2022-11-26 151528](https://user-images.githubusercontent.com/71372371/204093680-52962239-b580-40d7-8c74-a14fadaadd8a.png)

</details>

### **Voilà! Les VMWare Tools ont été installé sur votre machine virtuelle. Vous pouvez le vérifier en constatant que le message sur Vsphere vous demandant des les installer à disparu.**
