
Noms des auteurs : DEUMENI DERVALD
Date de réalisation : 19/02/2025


## 1. Premier container

### 1.1. Hello World 

> Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

1. Docker a tenté de trouver l'image `hello-world:latest` en local, mais ne l'a pas trouvée.
2. Il a alors téléchargé l'image `hello-world` depuis **Docker Hub** (mentionné à l'étape 1.1).
3. Ensuite, Docker a créé un **container** à partir de cette image.
4. Ce container a exécuté un programme qui affiche un message de confirmation, puis il s'est arrêté immédiatement après son exécution
![image](https://github.com/user-attachments/assets/7c4f72d1-febd-4da0-8296-ae02cabbd0ef)

### 1.2.  Observer un container
apres avoir exécuté la commande `docker container ls -a` on peut voir les détails du container  
- **Identifiant du container** : `0aca120adcd6`
- **Nom du container** : `thirsty_lamport`
- **État du container** : `Exited (0) 47 seconds ago` (le container a terminé son exécution avec succès)
- **Nom de l’image utilisée** : `hello-world`
- **Provenance de l’image** : **Docker Hub**, comme mentionné dans le point `1.1`.
- **Commande exécutée par le container** : `"/hello"`

### Peut-on retrouver ces informations dans Docker Desktop ?
Oui, si Docker Desktop est installé, vous pouvez retrouver ces informations dans l'interface graphique :

1. **Ouvrir Docker Desktop**.
2. **Aller dans l’onglet "Containers"** : Vous verrez la liste des containers créés.
3. **Chercher "hello-world"** : Vous y verrez son **ID**, **nom**, **statut ("Exited")**, et l’image utilisée.
4. **Aller dans l’onglet "Images"** : Vous verrez `hello-world` comme une image disponible en local. 

### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? 
![image](https://github.com/user-attachments/assets/ceaf2359-113a-41ee-96ed-dbfdfb831398)

La Commande docker run ´hello-world´

Cette commande exécute un conteneur basé sur l'image hello-world.
Si l'image n'est pas déjà présente sur le système, Docker la télécharge depuis Docker Hub.
Le conteneur affiche ensuite un message de bienvenue et s’arrête immédiatement.

2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  
3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! 

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 
2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? 
3. Dans le container, quels sont les processus présents?  Et leurs PIDs? 
4. Avec quel utilisateur êtes-vous loggé? 
5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 
2.  Votre container a-t'il des **ports** ouverts?  


### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 


## 3. Construire des images

### 3.1. Figer un container 


### 3.2. Créer une image sur base d'un Dockerfile


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python