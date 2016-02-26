
#**Capistrano dans Jenkins** #


## **Ruby** ##

Capistrano nécessite Ruby pour fonctionner. 

Installons les paquets nécessaires à son fonctionnement

> sudo apt-get update 
> sudo apt-get install git-core curl zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev python-software-properties libffi-dev

**Important : pour toutes les commandes de ce document, ne pas les  exécuter en root ni avec sudo, mais avec l'utilisateur qui déploiera l'application**

Installer rbenv pour gérer l'environnement de Ruby (choix des versions, etc...)

> cd 
> touch .profile 
> 
> git clone git://github.com/sstephenson/rbenv.git .rbenv
> 
> echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.profile
> echo 'eval "$(rbenv init -)"' >> ~/.profile
> 
> git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
> 
> echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.profile
> 

> ~/.rbenv/plugins/rbenv-gem-rehash

Se déconnecter et se reconnecter sur le serveur distant, puis lancer les commandes

> rbenv install 2.2.3
> rbenv global 2.2.3

Vérifier la version de Ruby utilisée
> ruby -v

##**Bundler et Capistrano**##

Bundler gère les dépendances pour les projets Ruby, et va être utile pour note outil de déploiement.

Installer bundler

> gem install bundler

Ajouter un fichier Gemfile dans votre projet puis l'éditer pour insérer 

    group :development do
      gem "capistrano", "~> 3.4"
    end


Pour installer capistrano, il suffit de lancer

> bundle install

Puis pour initilaiser capistrano dans le projet, lancer la commande

> bundle exec cap install

Cela ajoutera les fichiers suivants dans votre projet :

    ├── Capfile
    ├── config
    │   ├── deploy
    │   │   ├── production.rb
    │   │   └── staging.rb
    │   └── deploy.rb
    └── lib
        └── capistrano
                └── tasks

Vous remarquerez dans le dossier config/deploy daux fichiers : production.rb et staging.rb. Ce sont les deux environnements où capistrano déploiera le code par défaut. Avec Capistrano on appelle cela des stages. Il est possible de les personnaliser ou d'en créer d'autres par la commande :

> bundle exec cap install STAGES=local,sandbox,qa,production

Si le dossier lib n'existe pas, créer les dossiers avec cette commande (à lancer à la racine de votre projet)

> mkdir lib && mkdir lib/capistrano && mkdir lib/capistrano/tasks

Quelques exemples de commandes :

    # liste de toutes les tasks disponibles
    $ bundle exec cap -T
    
    # déploie dans le stage 'staging'
    $ bundle exec cap staging deploy
    
    # déploie dans le stage 'production'
    $ bundle exec cap production deploy
    
    # simule le déploiement dans le stage production
    # cette action ne modifie rien
    $ bundle exec cap production deploy --dry-run
    
    # liste de dépendances des tasks
    $ bundle exec cap production deploy --prereqs
    
    # --trace détaille dans la console chaque action effectuée pendant une task (deploy ou autre)
    $ bundle exec cap production deploy --trace

##**Bitbucket**##

Afin de mener à bien nos opérations de déploiement, il nous faut paramétrer notre utilisateur chargé du déploiement pour qu'il puisse accéder à nos sources versionnés sur Bitbucket.

###1) SSH ###
Capistrano utilise ssh pour déployer l'application On va donc vérifier qu'il est installé :

> ssh -v

Si il est installé, on devrait voir une réponse de ce genre : 

    usage: ssh [-1246AaCfgKkMNnqsTtVvXxYy] [-b bind_address] [-c cipher_spec]
               [-D [bind_address:]port] [-e escape_char] [-F configfile]
               [-I pkcs11] [-i identity_file]
               [-L [bind_address:]port:host:hostport]
               [-l login_name] [-m mac_spec] [-O ctl_cmd] [-o option] [-p port]
    [-R [bind_address:]port:host:hostport] [-S ctl_path]
               [-W host:port] [-w local_tun[:remote_tun]]
               [user@]hostname [command]>

Ensuite on va vérifier le profil ssh de notre utilisateur :

> ls -a ~/.ssh

Si un profil ssh existe déjà, la console devrait afficher :

    .        ..        id_rsa        id_rsa.pub    known_hosts

Si ce n'est pas le cas, on va créer le profil. Lancer la commande suivante pour générer une paire de clés privée et publique :

> ssh-keygen

Le message suivant s'affiche :

    Generating public/private rsa key pair.
    Enter file in which to save the key (/home/nameofmydeploymentuser/.ssh/id_rsa):

Tapez 'Entrée' pour accepter la location par défaut des clés ssh. Puis tapez Entrée deux fois pour générer les clés.

On affiche à nouveau le contenu du dossier .ssh pour vérifier que nos fichiers id_rsa et id-rsa.pub sont présents :

> ls -a ~/.ssh

On démarre le ssh-agent : 

> ssh-agent /bin/bash

On charge notre nouvelle clé privée 

> ssh-add ~/.ssh/id_rsa

###2) Authentification ssh avec Bitbucket ###

Aller sur Bitbucket. Dans le repository qui contient les sources de notre application,  cliquer sur Settings (menu à gauche) , puis cliquer sur Deployment keys.

Cliquer sur le bouton bleu Add key. Une fenêtre s'affiche, renseigner le label (pour idenitifer la clé plus facilement) puis copier le contenu du fichier id_rsa.pub précédemment créée (il s'agit de la clé publique) dans le champ 'Key*, puis confirmer en cliquant sur 'Add key'.

![add ssh key bitbucket](https://confluence.atlassian.com/bitbucket/files/304578655/add_ssh_key.png)

Votre utilisateur pourra désormais accéder au contenu de votre repository en lecture uniquement, ce qui nous suffit pour déployer l'application.


##**Configuration du déploiement**##

Toute la configuration du déploiement va se passer dans les fichiers suivants :

 - config/deploy.rb : Ce fichier  contient la configuration qui s'appliquera à l'ensemble des stages existants. Il réécrit la configuration de déploiement par défaut de capistrano;
 
 - config/deploy/*.rb : Tous les fichiers contenus dans ce dossier sont les configurations spécifiques à chaque stage. 

Dans deploy.rb, on peut par exemple  overrider les variables suivantes :

    set :application, 'Example application name'
    set :repo_url, 'git@bitbucket.org:MyBitbucketUser/MyRepo.git'
    set :branch, 'master'
    
    server 'deployment_server.dev',
       user: 'deployment_user',
       roles: %w{web app},
       ssh_options: {
         user: 'deployment_user', # overrides user setting above
         keys: %w(/home/deployment_user/.ssh/id_rsa),
         forward_agent: false,
         auth_methods: %w(publickey)
       }

*Avec la réécriture de la variable server on définit le serveur sur lequel sera déployé l'application.*
    
Le fichier est commenté et contient toutes les variables possibles que l'on peut overrider dans ce fichiermais aussi dans les fichiers spécifiques aux stages. D'ailleurs ajoutons une valeur pour le stage 'staging' (fichier config/deploy/staging.rb) :

    set :deploy_to, '/var/www/my_staging_folder/'

Et dans config/deploy/production.rb

    set :deploy_to, '/var/www/my_production_folder/'

Avec ces deux variables, nous avons définis les dossiers qui seront utilisés pour le déploiement du site de test et du site de production.

Pour lancer un déploiement de la version de test, on exécute la commande (on utilise --trace pour voir les erreurs) :

> bundle exec cap staging deploy --trace

Si tout s'est bien passé, un dossier est crée là ou vous avez définit la variable :deploy_to pour le stage 'staging'. Son arborescence ressemble à ceci :

    ├── current -> /var/www/my_app_name/releases/20150120114500/
    ├── releases
    │   ├── 20150080072500
    ├── repo
    │   └── <VCS related data>
    ├── revisions.log
    └── shared
        └── <linked_files and linked_dirs>


L'élément 'current' est un lien symbolique qui pointe sur la dernière release enregistrée. Le dossier shared contient les éléments fixes qui seront intégrés à chaque release.

Un autre exemple pour conserver les fichiers que l'on ne souhaite pas versionner ou redéployés (fichiers statiques)  :

Copier les fichiers statiques qui ne doivent pas être ré-uploadés à chaque déploiement dans 'current'. Puis les 'linkés' dans vos fichiers de conf deploy.rb ou config/deploy/*.rb en ajoutant :



> set :linked_dirs, fetch(:linked_dirs, []).push('dirname')

qui crée un lien symbolique vers le dossier 'dirname' dans /path/to/my/deploy/project/shared et inversement, ou :

> set :linked_files, fetch(:linked_files, []).push('dirname/file1', 'dirname/file2')

qui crée un lien symbolique vers les fichiers 'dirname/file1' et 'dirname/file2' dans /path/to/my/deploy/project/shared et inversement:

Pour aller plus loin sur la configuration de Capistrano : http://capistranorb.com/documentation/getting-started/configuration/


##**Configuration dans Jenkins**##

Une des bonnes pratiques consiste à créer un build chargé du déploiement et un build qui valide nos sources. Cela nous permet de ne lancer le build de déploiement que lorsque le build de validation est en status SUCCESS.

Tout d'abord on va autoriser notre utilisateur sur Jenkins à utiliser rbenv. Copier le dossier rbenv de l'utilisateur de déploiement dans le home de jenkins (par défaut /var/lib/jenkins) et le fichier .profile qui initialise rbenv au démarrage de la session SSH

> cp -a /home/userdedeploiement/.rbenv /var:lib/jenkins/.rbenv  cp -a
> cp -a /home/userdedeploiement/.profile /var:lib/jenkins/.profile

Nous créons un nouvel item dans Jenkins,  qui sera notre projet de déploiement. Dans la configuration dans le champ 'Ce qui déclenche le build' cocher 'Construire après le build sur d'autres projets et cocher 'Déclencher que si la construction est stable'. Puis dans 'Options avancées' on coche 'Utiliser un répertoire de travail spécifique' puis on renseigne le chemin de ce répertoire. 

Dans ce nouveau projet on crée le build.xml auquel on ajoute la tâche 'deploy' :

    <?xml version="1.0" encoding="UTF-8"?>
    <project name="Déploiement Capistrano" default="deploy" basedir="../">
    
        <property name="source" value="magento2" />
    
        <target name="deploy">
            <exec logoutput="true" dir="${project.basedir}/${source}" command="bundle install" escape="false" />
            <exec logoutput="true" dir="${project.basedir}/${source}" command="bundle exec cap staging deploy --trace" escape="false" />
        </target>
    
    </project>

Le build s'éxécute et déploie notre code par rapport à la configuration du fichier config/deploy.rb et config/deploy/staging.rb


