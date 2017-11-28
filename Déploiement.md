# Docker
<p>Création de la docker-machine :<br>
<code>docker-machine create --driver virtualbox <strong>nom machine</strong></code></p>

<p>Configurer son shell pour s'interfacer avec la docker machine :<br>
<code>docker-machine env <nom machine></code> puis copier coller la commande affiché</p>

<p>Il faut ajouter le dossier <strong>app</strong> (contenant l'application Symfony) dans la liste des dossiers partagés de la VM avec le nom <strong>app</strong></p>

<p>Se connecter en SSH à la docker machine : <code>docker-machine SSH <strong>nom machine</strong></code><br>
Créer le fichier <code>/var/lib/boot2docker/bootlocal.sh</code> et y coller les lignes suivantes :
</p>

* <code>mkdir /home/docker/app</code>
* <code>mount -t vboxsf -o uid=1000,gid=50,umask=0000 app /home/docker/app</code>

<p>Sortir ensuite de la docker machine (<code>exit</code>) puis la redémarrer (<code>docker-machine restart <strong>nom machine</strong>)</code></p>

# Lancer les conteneur
Pour lever les conteneurs, il faut lancer la commande `docker-compose up -d`.<br>
Installer les dépendances php avec `composer install` puis attribuer le propriétaire `www-data` aux dossiers de cache et de logs

# Identifiants de connexion BDD
Saisir les identifiants de connexion à la BDD dans `/app/config/parameters.yml`