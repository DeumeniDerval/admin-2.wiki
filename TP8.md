# TP8 :  Docker Swarm & High availability


# 1.  Publier une image Docker sur dockerHub

On commence par build notre image en lui donnant le nom : jeremie78/nginx:1.0.

<img width="672" height="565" alt="Capture d'écran 2025-05-28 194247" src="https://github.com/user-attachments/assets/6c162e83-4187-4fdf-ade7-63d5a43f9658" />

Puis on se login, et on push l'image sur notre repo docker.

<img width="706" height="483" alt="Capture d'écran 2025-05-28 194309" src="https://github.com/user-attachments/assets/507548ab-591c-454f-a121-779a9551c8ff" />

On la voit sur le dashboard web.

<img width="924" height="514" alt="Capture d'écran 2025-05-28 194336" src="https://github.com/user-attachments/assets/b392f1c6-85a0-4615-b53c-0efe0ebc1b3c" />

On peut maintenant la télécharger et la lancer depuis n'importe où.

<img width="552" height="223" alt="Capture d'écran 2025-05-28 201307" src="https://github.com/user-attachments/assets/31c11db7-3825-427a-956c-ddd9d98efefe" />

On constate qu'elle est fonctionelle, la page est bien en ligne.

<img width="412" height="181" alt="Capture d'écran 2025-05-28 201221" src="https://github.com/user-attachments/assets/f32b2065-3e50-46b3-b025-daa358626117" />

# 2. Mise en place de votre Swarm

Le swarm est composé de deux noeuds, un manager et un worker. On commence par l'initier sur le manager.

<img width="948" height="136" alt="Capture d'écran 2025-05-29 191748" src="https://github.com/user-attachments/assets/ac59a3ba-8279-4ead-a88d-c75057be1c56" />

Puis on le rejoint avec le worker.

<img width="1076" height="37" alt="Capture d'écran 2025-05-29 191812" src="https://github.com/user-attachments/assets/49ddd491-eb1a-48b2-8b4a-f762e73ca333" />

On constate avec `docker swarm info`.

<img width="283" height="408" alt="Capture d'écran 2025-05-29 192031" src="https://github.com/user-attachments/assets/4efee09e-a7e0-4778-8d55-afa2472cd3e3" />

Enfin, on démarre le service avec `docker service create --name web -p 8080:80 --replicas 2 jeremis78/nginx:1.0`. On obtient des détails avec la commande `docker service inspect --pretty`

<img width="1678" height="501" alt="Capture d'écran 2025-05-29 204825_" src="https://github.com/user-attachments/assets/48bd3a58-464d-44fe-81b4-d1f5c8576019" />

## Réponses aux questions

- Comment changer le type d'un node?  
Avec `docker node promote` pour passer un node worker en manager, et `demote` pour passer un node manager en worker.

- Quelles commandes `docker node` sont disponibles, et lesquelles pourraient vous être utiles ?  
 En plus des commandes `promote`, `demote` et `ls`, s'ajoute celles-ci :
  - `inspect`, qui fournit des informations sur un node
  - `ps`, qui liste les taches tournant sur un node
  - `rm`, qui enleve un node du swarm
  - `update`, qui met à jour les paramètres d'un node

- Après avoir lancé pour la première fois votre service, sur quels nodes ce service est-il exécuté?  Comment avez-vous obtenu la réponse ?  
 Sur autant de node qu'il faut pour atteindre les deux replicas, deux en l'occurrence. La commande `docker service ps` permet de le savoir.
<img width="854" height="71" alt="Capture d'écran 2025-08-27 091225" src="https://github.com/user-attachments/assets/89d39a36-8828-4c49-8598-8543ee310683" />

- Le service a été lancé sur un port spécifique.  Sur quel(s) VPS ce port est-il ouvert ?  
 Sur les deux VPS

- Que se passe-t'il si vous stoppez un node ?  Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?  
 Le service se lance sur un autre node pour compenser. Si il y avait une seule réplique, il y aura une certaine période d'indisponibilité le temps qu'un autre node démarre le service.

# 3. DNS Round robin

On ajoute un deuxieme RR A pour chaque FQDN concerné.   

<img width="323" height="71" alt="Capture d'écran 2025-08-27 052043" src="https://github.com/user-attachments/assets/0d828e45-b663-482f-9acf-030de31fc6d2" />

On observe les deux IP dans la réponse DNS

<img width="611" height="407" alt="Capture d'écran 2025-08-27 085800" src="https://github.com/user-attachments/assets/3804a969-3416-4961-845b-599e17e4cd2e" />