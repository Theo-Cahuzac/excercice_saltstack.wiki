```
FROM saltstack/salt:latest

# Activer auto_accept
RUN mkdir -p /etc/salt/master.d
RUN echo "auto_accept: True" > /etc/salt/master.d/auto.conf

# Config du minion
RUN mkdir -p /etc/salt/minion.d
RUN echo "id: local-minion" > /etc/salt/minion_id

# Dossier states vide
RUN mkdir -p /srv/salt

CMD salt-master -d && salt-minion -l info

```
Lancer le conteneur docker : 
`docker run -it theo/salt-lab`

tester si ca fonctionne : 

`salt '*' test.ping`

créer le state : 

```
echo "hello:
  cmd.run:
    - name: 'echo \"Hello Salt!\" > /tmp/hello.txt'
" > /srv/salt/hello.sls

```

Applique la configuration : 

`salt '*' state.apply hello`


### Vérifier le résultat

Dans le minion :

`cat /tmp/hello.txt`


Le fichier doit contenir :

_Hello Salt!_