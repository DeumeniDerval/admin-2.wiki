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

Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 

