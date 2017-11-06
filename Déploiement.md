# Docker
<p>Création de la docker-machine :<br>
<code>docker-machine create --driver virtualbox <nom machine></code></p>

<p>Configurer son shell pour s'interfacer avec la docker machine :<br>
<code>docker-machine env <nom machine></code> puis copier coller la commande affiché</p>

<p>Il faut ajouter le dossier <strong>app</strong> (contenant l'application Symfony) dans la liste des dossiers partagés de la VM</p>

<p>Se connecter en SSH à la docker machine : <code>docker-machine SSH <nom machine></code><br>
Créer le fichier <code>/var</code></p>