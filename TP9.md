# TP9 :  High Throughput on Woodytoys


# 1. Un nouveau service Web pour WoodyToys avec Docker Stack

## Découverte du service Web 

- Expliquez sur votre Wiki pourquoi l'utilisation de la directive `build`ne convient pas dans le contexte Docker Swarm.  

La directive `build` n'est plus valide, puisqu'elle s'appuie sur un Dockerfile, qui lui meme peut s'appuyer sur d'autres fichiers locaux, qui ne sont pas garantis d'être présents sur toues les nodes.

- Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.  

Un reverse proxy sert de point d'entrée à l'infrastructure et d'intérmédiaire entre le serveur front-end, qui sert les fichiers statiques de la page web, et de l'API qui communique avec un base de données ou sont stockées les informations dynamiques

<img width="981" height="571" alt="woody_base" src="https://github.com/user-attachments/assets/ae608084-353b-44ab-affc-8fc0e1b040d2" />

## Déploiement sur Swarm

- Documentez l'adaptation du service afin de le faire tourner sur Swarm.  
 
On remplace d'abord les directives build par des directives images, pointant vers des images prébuildées et uploadées sur Docker Hub (on peut s'aider d'un `build_push.sh`). On spécifie combien de réplicas on veut par service. Enfin, on spécifie un allias pour le réseau, car il n'est plus possible de nommer les conteneurs. Voici le résultat :  

```
version: "3.9"

services:
  db:
    image: jeremie78/database:1.0
    cap_add:
      - SYS_NICE
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    deploy:
      replicas: 1
    networks:
      default:
        aliases:
          - db
  api:
    image: jeremie78/api:1.1
    deploy:
      replicas: 1
    networks:
      default:
        aliases:
          - api

  front:
    image: jeremie78/front:1.0
    deploy:
      replicas: 1
    networks:
      default:
        aliases:
          - front

  reverse:
    image: jeremie78/reverse-proxy:1.0
    ports:
      - "80:8080"
    depends_on:
      - front
      - api
    deploy:
      replicas: 1
    networks:
      default:
        aliases:
        - reverse
```

- Documentez vos observation et analyses des limitations, en détaillant les performances chiffrées observées.  
Grace à la commande `time wget -r`, on remarque que le chargement de l'HTML est très rapide, mais que la grosse image de 5mo prend beaucoup plus de temps. Les requêtes à la base de données sont également très longues

<img width="1514" height="595" alt="Capture d'écran 2025-08-27 105317" src="https://github.com/user-attachments/assets/45482cb4-862d-4d0a-81b3-aee65959ba00" />

On peut trouver plusieurs limites à ce type d'infrastructure :  
- Base de données comme point unique de défaillance : la BDD n'a qu'une seule replica, si elle tombe plus rien ne marche  
Solution : Mettre en place une réplication MariaDB/MySQL (master/replica ou cluster Galera).  

- Le deploiement de la stack est dépendant de Docker Hub  
Solution : Héberger un registry privé

#### Questions 
>1. Est-ce que l'augmentation du nombre de replicas résout les problèmes ? Répondez en comparant les premiers chiffres de performance observés avec des mesures effectuées après la modification.  Pour chacune des trois limitations, commentez les éventuelles améliorations en étant critiques (les limitations artificielles ne sont peut-être pas représentatives de la réalité).  

<img width="1514" height="595" alt="Capture d'écran 2025-08-27 105317" src="https://github.com/user-attachments/assets/1086b19d-1853-46d6-9b2f-087f21ff9623" />

On ne remarque aucune différence de temps de chargment avec 2 replicas sur le reverse proxy, le front end et l'API, les requêtes à la BDD sont toujours aussi longues. En effet, quelque soit le nombre de replicas, il n'y en aura toujours qu'une seule à la fois pour travailler qur une requête.  
>2. Est-ce qu'il y des choses que vous pouvez mettre en place au niveau de Docker Swarm (outre les réplicas) pour améliorer les performances ? (Hints: `healthchecks`(pour l'api) et `placement constraint` (pour la database))  
- En connaissant l'état de santé de chaque replica, il est évident qu'éviter d'envoyer du traffic à une instance en mauvaise santé entrainerrait une amélioration de la fiabilité/rapidité.  
- En faisant en sorte que la BDD et l'API sois sur la même machine, on pourrait éviter des communications inutiles entre nodes et ainsi espérer gagner en performance.


# 2. Mise en place d'une cache

- Documentez la mise en place du service Redis
On rajoute un service à la stack :  
```
  redis:
    image: redis
    deploy:
      replicas: 1
    networks:
      default:
        aliases:
          - redis
```

Puis, on l'implémente dans le code de l'api. Par exemple, ici, sur l'Endpoint products/last qui est un de ceux qui prenait le plus de temps.  
```
@app.route('/api/products/last', methods=['GET'])
def get_last_product():
    last_product = redis_db.get("last")             #On recherche les données dans le cache.
    if last_product is None:                        #Si la requête est infructueuse...
        last_product = woody.get_last_product()     #On se résout à faire le calcul # note: it's a very slow db query (not anymore !)
        redis_db.setex("last",60,last_product)      #Puis on stocke le résultat pour de future utilisation.
    return f'db: {datetime.now()} - {last_product}'
```
- Documentez les mesures de performances obtenues après cette modification.  
Avant :

<img width="1519" height="272" alt="Capture d'écran 2025-08-27 113621" src="https://github.com/user-attachments/assets/1fd1e6b5-ab04-4a68-af9d-5075e36b8d19" />

Après :

<img width="1513" height="269" alt="Capture d'écran 2025-08-27 113641" src="https://github.com/user-attachments/assets/79cdca80-6ea3-4603-b40f-901ad8981105" />

- Analysez ces mesures : Est-ce que cette cache améliore les performances ? de combien ?  
Le gain de performance est presque infini, on passe de 15s à même pas un dixième de seconde.

# 3. CDN

Je n'ai pas pu implémenter le service de CDN, car l'inscription à celui-ci nécessitait l'entrée de coordonnées bancaires.
Sa mise en place nécessite la création d'un RR CNAME qui allias un sous domaine de notre site, et qui le redirige vers le domaine du CDN ou seront stockées les données. Ceci a généralement pour effet d'améliorer les performances, puisque le CDN est optimisé pour le stockage et la distribution de contenu volumineux.
# 4. Database

Citer et expliquer sur votre Wiki une solution pour améliorer les performances au niveau d'une DB? (une brève description et la présentation de l'un ou l'autre avantage, inconvenient, particularité, ... sont suffisants)


En ayant deux instances paralèles de la base de données, on pourrait en dédier une à l'écriture et l'autre à l'écriture, de sorte que les deux types de requêtes ne se croisent pas quand ce n'est pas nécessaire (en accédant à deux ressources différentes par exemple).