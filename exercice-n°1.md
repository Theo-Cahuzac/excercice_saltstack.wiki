### Exercice : Prise en main de SaltStack avec Docker

Cet exercice permet de découvrir rapidement SaltStack en exécutant un state simple sur un minion via un master Salt.

**DISCLAIMER** : Dans un environnement de production réel, ce type de configuration ne serait évidemment pas réalisé manuellement et encore moins de manière simplifiée comme ici.
Cependant, dans un objectif purement pédagogique, et compte tenu des contraintes de temps ainsi que de la qualité limitée du réseau Wi-Fi de l’EPHEC, nous avons volontairement choisi de nous limiter à un réglage direct via des fichiers de configuration


### 1. Lancer les conteneurs avec le fichier .yml (Master + Minion)

```
# docker-compose.yml
version: "3.9"

services:
  master:
    image: saltstack/salt:latest
    container_name: salt-master      
    command: salt-master -l info     # salt-master : lance le master, -l info : pour les logs
    ports:
      - "4505:4505"           # 4505 → Event Publisher; 4506 → Return Channel 
      - "4506:4506"
    volumes:
      - ./srv/salt:/srv/salt  # pour y mettre des states
    networks:
      - saltnet

  minion:
    image: saltstack/salt:latest
    container_name: salt-minion
    command: salt-minion -l info
    depends_on:
      - master
    environment:
      - SALT_MASTER=salt-master
    networks:
      - saltnet

networks:
  saltnet:
```


### 2. Configurer le minion

Entrer dans le conteneur minion :

`docker exec -it salt-minion sh`


Créer le fichier /etc/salt/minion :

```
echo "master: salt-master" > /etc/salt/minion
echo "id: minion1" >> /etc/salt/minion
```


**Redémarrer le minion** :

`docker restart salt-minion`


### 3. Accepter la clé du minion sur le master

**Entrer dans le master** :

`docker exec -it salt-master sh`


Lister les clés :

`salt-key -L`


Accepter la clé :

`salt-key -A -y`


**Tester la communication** :

`salt '*' test.ping`

### 4. Créer un State Salt simple

Créer le fichier /srv/salt/hello.sls sur le master :

```
echo "hello:
  cmd.run:
    - name: 'echo \"Hello Salt!\" > /tmp/hello.txt'
" > /srv/salt/hello.sls

```

### 5. Appliquer le State sur le minion

Depuis le master :

`salt '*' state.apply hello`

### 6. Vérifier le résultat

Dans le minion :

`cat /tmp/hello.txt`


Le fichier doit contenir :

_Hello Salt!_

### Exercice fini !