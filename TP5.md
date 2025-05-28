# TP5 : Configuration du service web public

### Mise en place de l'environnement de travail

On créé un dossier web dans notre ~, avec un sous dossier pour chaque service et un dossier pour les données du site.

![Capture d'écran 2025-05-28 034006](https://github.com/user-attachments/assets/d9d9595f-eea7-475c-a672-414d7ef0652c)

# 1. Configuration de base d'un serveur web


On lance un conteneur avec ce compose :

![Capture d_écran 2025-05-24 181248](https://github.com/user-attachments/assets/d5527ef7-7f13-445d-a8e5-d98357893e30)


Qui utilise l'image Nginx, ouvre le port 80 et mappe les volumes de configuration pour nginx et de données pour les pages (ce dernier contient des fichiers HTML basiques).
Voici le fichier de configuration pour Nginx :

![Capture d_écran 2025-05-24 184335](https://github.com/user-attachments/assets/0a4df144-fe59-4184-8bf4-73cf08f8bf8c)


On y définit les deux Host virtuels ainsi que le formatage et la redirection des logs
On oublie pas de rajouter les RR dans le fichier de zone :

```
www.l1-5.ephec-ti.be. IN A 54.36.181.37
blog.l1-5.ephec-ti.be. IN A 54.36.181.37
```

Une fois le service lancé, on peut accéder aux deux pages :

![Capture d_écran 2025-05-24 185246](https://github.com/user-attachments/assets/e69c7032-efe1-4465-b788-3bd87e9af009)
![Capture d_écran 2025-05-24 185252](https://github.com/user-attachments/assets/381b5449-9146-4faf-b75d-5da94b53c8f2)


On observe également que les logs fonctionnent :

![Capture d_écran 2025-05-24 185747](https://github.com/user-attachments/assets/119bc44d-1e70-41f1-8425-39237f0d851e)


# 2. Site web dynamique


On commence par rajouter les deux services au compose :

![Capture d_écran 2025-05-25 175033](https://github.com/user-attachments/assets/48d6fc7a-6988-4eb3-a433-82098db42661)

 
Pour php, on spécifie le Dockerfile et on monte le même dossier de données que nginx. Pour la db, on définit la variable d'environnement pour le mot de passe.
A coté du index.html de l'host www, on crée le fichier products.php, en définissant les variables pour l'accès à la db :

![Capture d_écran 2025-05-25 175629](https://github.com/user-attachments/assets/e700195a-d595-478d-939d-0ef5f50c9385)

Dans le nginx.conf, on rajoute le bloc pour la redirection vers le serveur php dans la section de l'host www. :

![Capture d_écran 2025-05-25 175904](https://github.com/user-attachments/assets/d925448a-87e3-48d7-b529-95c5bbc9c7bf)

Enfin, on recupere l'IP du conteneur de la db avec docker inspect, et on injecte le script d'initialisation SQL :

![Capture d_écran 2025-05-25 173930](https://github.com/user-attachments/assets/50e8744c-46ae-4faa-a0b3-45f89a947b6e)

On devrait normalement pouvoir accéder au catalogue Woodytoys depuis un navigateur, en se rendant sur www.l1-5.ephec-ti.be/products.php :

![Capture d_écran 2025-05-25 180459](https://github.com/user-attachments/assets/c22839eb-2f6c-4782-a761-95eea9cbec02)

On voit bien dans les logs la redirection vers le serveur php :

![Capture d_écran 2025-05-25 180530](https://github.com/user-attachments/assets/a773807a-fb11-4b4a-a43c-a24a8359dcea)