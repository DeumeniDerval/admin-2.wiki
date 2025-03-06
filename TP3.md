# TP3 : Sécurisation des VPS

Noms des auteurs :  DEUMENI TCHAMENI DERVAL
Date de réalisation : 28/02/2024
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [ ] Mettre à jour le système d'exploitation
- [ ] Modifier le port d'écoute SSH par défaut. 
Le port d'ecoute a été modifié et est maintenant sur le port 57839

![image](https://github.com/user-attachments/assets/439cbd88-76ea-4b03-84be-b3cb0c43ce67)
 
- [ ] Créer un utilisateur avec des droits restreints

Crée un utilisateur avec des droits restreints

![image](https://github.com/user-attachments/assets/b569dc2b-f915-4200-8f22-e36a9ef727ee)

l'ajouter un groupe "docker"

![image](https://github.com/user-attachments/assets/5b93834d-f8ad-47bc-adf4-f75095d9755f)

vérification de la connexion ssh

![image](https://github.com/user-attachments/assets/3b5c0fa7-df5c-42a8-9a3c-6f769407eefe)


- [ ] Désactiver l'accès SSH de l'utilisateur ```root```

Apres avoir tapé la commande `sudo nano /etc/ssh/sshd_config` on peut dans le fichier de configuration ssh activé ou desactivé l'acces ssh de root

![image](https://github.com/user-attachments/assets/f54d3215-5c80-4736-b332-e1a496897609)

- [ ] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

Apres avoir installé le pare-feu `ufw` 

![image](https://github.com/user-attachments/assets/02ccb227-505c-48b1-bdf7-8e458fd57fc3)

Je l'active avec la commande `sudo ufw enable`
Apres il faut autoriser les connexion ssh et dns respectivement sur les ports 57839 et 53

![image](https://github.com/user-attachments/assets/de5df5ef-4505-4257-bf41-d98d5f51532e)

![image](https://github.com/user-attachments/assets/80d8f463-6cf7-4ee4-b86b-a21cd74bb8ec)

Refuser les autres connexions entrantes par defaut

![image](https://github.com/user-attachments/assets/f63cc1f7-c514-4885-a132-fec678cbe2f4)

Vérification avec la commande `nmap` s'il n'y pas d'autres port ouverts

![image](https://github.com/user-attachments/assets/3ed864df-fbdc-4284-8c0c-b1e238238134)

grâce au `netstat` on peut voir les services qui tournent 

![image](https://github.com/user-attachments/assets/d9a451e2-aeea-4e28-b09c-da0f43b9d1af)


pour désactivé le service j'ai modifié le LLMNR en enlevant le # et en lui donnant la valeur **no**

![image](https://github.com/user-attachments/assets/1183121c-2f35-40ce-9132-bdcf19489892)






- [ ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

Installation de Fail2ban 

![image](https://github.com/user-attachments/assets/30ca6967-54f5-4e5a-b7a4-d185fc2fe0cb)

En suite il faut modifier le fichier de configuration de Fail2ban `jail.conf` on commence par faire une copie du fichier qui va être modifier en l'appelant `jail.local` pour qu'en cas de mise à jour les modifications ne sont pas perdues.

![image](https://github.com/user-attachments/assets/b0fbf7f0-235a-4bb7-bb18-a47ec0d8bf30)

Dans le fichier de configuration jail.local on va rajouter le paramètre `enable` qui active la surveillance du service SSH par Fail2ban 

![image](https://github.com/user-attachments/assets/5f243f96-ebf8-40d6-8a2a-023045620c52)

maintenant on applique les modifications en redémarrant le service 

![image](https://github.com/user-attachments/assets/0d983162-35c0-4d1c-8c34-fbca373d2816)






## 2. Mise en place de l'authentification SSH par clé

On va utilisez la commande `ssh-keygen` pour créer une paire de clés basé sur la methode `ed25519 ` et après ajouté la passphrase qui sera demander a la connexion sur le serveur  

![image](https://github.com/user-attachments/assets/12add9f4-a401-4bb6-9bd6-dbe6e90f1ab4)

on pet voir que la clé privée est enregistrée dans ce répertoire `/home/debian/.ssh/id_ed25519` et la clé publique ici ` /home/debian/.ssh/id_ed25519.pub`

avec la commande `cat` on peut voir la clé public
![image](https://github.com/user-attachments/assets/18cfe7c4-a22b-4a85-b824-9043b18bdf59)

J'applique la clé privée au serveur ce qui permet au serveur de reconnaitre la clé lors de la connexion sur le serveur 

![image](https://github.com/user-attachments/assets/03dedf2c-d9a0-4872-b935-1ad845975b39)

la commande `ssh-copy-id` permet de copier la clé sur le serveur et on peut voir sur la capture que la clé a été crée après avoir entré le mot de passe

![image](https://github.com/user-attachments/assets/cab78234-efce-4dfb-b7a0-a198f623979c)

Et maintenant le log dit qu'on peut désormais essayer de se connecté avec la commande `ssh -p57839 debian@54.36.183.214`

![image](https://github.com/user-attachments/assets/3bafba8d-6336-4ac7-9825-c83e7f3157c9)

on peut voir que le mot de passe de l'utilisateur n'est plus demandé mais plustôt le mot de passe de la clé
![image](https://github.com/user-attachments/assets/245e02bf-5c12-44de-bff4-bb8472e38ad5)

Maintenant je dois copié la clé en local pour pouvoir me connecter depuis le shell. pour cela j'utilise la commande `scp` pour copié la clé sur en local.

![image](https://github.com/user-attachments/assets/f38d6a48-b60f-41fa-a961-54c551b608fb)

après je vérifie qu'elle a bien été copiée avec la commande `ls`

![image](https://github.com/user-attachments/assets/383c2b46-74e7-4e1a-be41-241ee5989593)

Apres l'avoir copié en local je dois la sécurité parce qu'une clé privée ne doit pas être accessible à tout le monde. pour cela je vais restreindre les permission avec la commande `icacls` 

cette commande supprime l'héritage des permissions du dossier et applique uniquement les permissions spécifiées manuellement et accorde le full contrôle à l'utilisateur **derva**

![image](https://github.com/user-attachments/assets/b3cf6ac1-eb06-40c8-aa0a-787bed32d663)

Maintenant je peux me connecter sans utiliser le mot de passe mais plutôt le passphrase for key que j'ai à la création de clé

![image](https://github.com/user-attachments/assets/11fccced-7a68-4a7a-a69f-24fa046c8d16)





Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

Test sur le container ¨hello-world¨ avec la commande `docker run`

![image](https://github.com/user-attachments/assets/a044a8a5-555d-4772-8fac-0718b0c2928c)
Déploiement de la page web statique vers un container Docker:

je commence par crée un répertoire **mon-website** et a l'intérieure je crée un fichier index.html

![image](https://github.com/user-attachments/assets/154e4695-de21-48c8-884e-04692392c335)

j'ai édité le fichier index.html comme suit 

![image](https://github.com/user-attachments/assets/8b7f807c-77d4-41ab-befe-de69a46f2b00)


Maintenant je vais créer une image sur base d'un Dockerfile dans le même répertoire que le fichier index.html pour lancer un container basé sur cette image après.Pour ca je dois crée un fichier dockerfiles avec la commande nano et l'éditer.

![image](https://github.com/user-attachments/assets/eb8aa779-f12c-43b4-9c60-c430ec50336f)

les intructions que j'ai mis dans le dockerfiles sont les suivante : 

Télécharge et utilise la dernière version de l’image officielle de Nginx (FROM).

Copie le fichier index.html dans le répertoire où Nginx sert les pages web (COPY).

![image](https://github.com/user-attachments/assets/b52a8807-6915-4e52-b6ac-bc7450c266cc)

Maintenat je dois construire l'image avec la commande `Docker build .` en précisant le nom de l'image et pour ca je dois être dans le répertoire ~/mon-website

![image](https://github.com/user-attachments/assets/a138d851-d380-4627-8c78-29805202b34b)

Maintenant je vais lancer un container en le mappant sur le port 80 et basé sur **mon-image**

![image](https://github.com/user-attachments/assets/dc7c9eb6-f22d-4043-ab01-787fda1869f2)

On voit que la page htlm ne s'affiche pas comme prévu
 
![image](https://github.com/user-attachments/assets/25844bd7-03e8-4020-a98d-e324fc607abf)

On peut voir au niveau des permissions que seul l'utilisateur root a accès au fichier index.html

le fichier a été ajouté avec l’utilisateur root car docker copie les fichiers en tant que root par défaut

![image](https://github.com/user-attachments/assets/d5d72f15-0c8f-4e50-b254-4d48cd26a110)

avec la commande `chmod` je vais changer les permissions du fichier 

![image](https://github.com/user-attachments/assets/8ef5c230-cb74-4cab-bf27-eb25178cde5b)

après je relance mon container 

![image](https://github.com/user-attachments/assets/dc9829c4-0874-4ff8-a926-f57f612f05fe)

après on peut voir que le fichier html s'affiche bien dans chrome

![image](https://github.com/user-attachments/assets/e641e872-ee23-4b89-bc6d-0b99d18db5db)


Indiquez sur quel VPS un site web a été déployé. 

http://54.36.183.214
