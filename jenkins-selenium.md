
# **Selenium dans Jenkins** #



####**1. Pré-requis**####
		
On ajoute la clé du dépôt de google

> wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
				
Puis on ajoute ce dépôt pour pouvoir télécharger Google Chrome : 
> sudo sh -c 'echo "deb https://dl.google.com/linux/chrome/deb/ stable main" > /etc/apt/sources.list.d/google-chrome.list'

On met à jour nos dépôts puis on installe les paquets nécessaires au fonctionnement de Selenium ( dont java et xvfb qui est un server d'affichage qui va gérer les opérations avec google chrome pour effectuer les tests)
		
> sudo apt-get update && sudo apt-get install -y openjdk-7-jre-headless xfonts-100dpixfonts-75dpi xfonts-scalable xfonts-cyrillic xvfb x11-apps imagemagick google-chrome-stable

On va créer un script qui nous permet de démarrer Xvfb automatiquement lorsque l'on lance la VM :

> sudo nano /etc/init.d/xvfb

Ouvrir le fichier crée et copier ce contenu :

    #!/bin/bash 
    if [ -z "$1" ]; then   
    	echo "`basename $0` {start|stop}"   
    	exit
    fi
     
    case "$1" in 
    start)   
    	/usr/bin/Xvfb :99 -ac -screen 0 1024x768x8 & 
    ;;
    stop)   
    	killall Xvfb 
    ;; 
    esac

Rendre ce fichier executable

> sudo chmod +x /etc/init.d/xvfb

Ajouter le lancement au démarrage 

> sudo update-rc.d xvfb defaults


####**2. Installation de Selenium HQ**####

On crée le dossier qui va contenir Selenium
> sudo mkdir /var/lib/selenium 

On télécharge l'archive de SeleniumHQ

> cd /var/lib/selenium
> sudo wget -O http://selenium-release.storage.googleapis.com/2.43/selenium-server-standalone-2.43.1.jar

On rend le fichier exécutable
> sudo chmod +x selenium-server.jar


####**3. Test du serveur Selenium**####

Démarrage de xvfb

> sudo /etc/init.d/xvfb start

Affectation de la variable d'environnement d'affichage pour Google Chrome. Attention la variable n'existera que le temps de votre session en ssh. Nous la paramètrerons plus tard dans Jenkins pour ne plus avoir à la créer

> export DISPLAY=":99"

Exécution d'une suite de test

> java -jar /var/lib/selenium/selenium-server.jar

Voilà le résultat si le serveur démarre correctement :

    11:09:06.708 INFO - Launching a standalone server
    11:09:06.738 INFO - Java: Oracle Corporation 24.95-b01
    11:09:06.738 INFO - OS: Linux 3.13.0-74-generic amd64
    11:09:06.750 INFO - v2.43.1, with Core v2.43.1. Built from revision 5163bce
    11:09:06.809 INFO - Default driver org.openqa.selenium.ie.InternetExplorerDriver registration is skipped: registration capabilities Capabilities [{platform=WINDOWS, ensureCleanSession=true, browserName=internet explorer, version=}] does not match with current platform: LINUX
    11:09:06.852 INFO - RemoteWebDriver instances should connect to: http://127.0.0.1:4444/wd/hub
    11:09:06.853 INFO - Version Jetty/5.1.x
    11:09:06.854 INFO - Started HttpContext[/selenium-server/driver,/selenium-server/driver]
    11:09:06.855 INFO - Started HttpContext[/selenium-server,/selenium-server]
    11:09:06.855 INFO - Started HttpContext[/,/]
    11:09:06.876 INFO - Started org.openqa.jetty.jetty.servlet.ServletHandler@1681b50e
    11:09:06.876 INFO - Started HttpContext[/wd,/wd]
    11:09:06.880 INFO - Started SocketListener on 0.0.0.0:4444
    11:09:06.880 INFO - Started org.openqa.jetty.jetty.Server@3304e92a

####**4. Paramétrage de Jenkins**####

Créer les dossiers qui accueilleront les tests et les résultats puis donner les permissions nécessaires à Jenkins pour pouvoir les utiliser

> sudo mkdir /home/jenkins
> sudo mkdir /home/jenkins/selenium 
> sudo mkdir /home/jenkins/selenium/test 
> sudo mkdir /home/jenkins/selenium/output 
> sudo chown -R jenkins /home/jenkins 
> sudo chmod -R 755 /home/jenkins/selenium/output/

Se connecter à l'interface de Jenkins via le navigateur :

    http://url-du-serveur:8080

Allez dans Administrer Jenkins > gestion des plugins, puis cliquer sur l'onglet "Disponibles".

Ajouter le plugin "Hudson Seleniumhq plugin"

Redémarrer Jenkins via l'interface graphique.

Allez dans Administrer Jenkins > configuration

Dans la section "Propriétés globales", cochez la case "Variables d'environnement" et ajouter la paire clé/valeur suivante :

> clé : DISPLAY 
> valeur : :99

Dans la section "Selenium Remote Control", configurer comme suit :

    htmlSuite Runner : /var/lib/selenium/selenium-server.jar
	
Sélectionner le projet et cliquer sur configurer. Dans la section Build > SeleniumHQ htmlSuite Run.

    browser : googlechrome
    startURL : http://url-de-la-page-a-tester
    suiteFile : /home/jenkins/selenium/test/suite.html
    resultFile: /home/jenkins/selenium/output/googlechrome-results.html
		
Cliquer sur "Sauver".

####**5. Création d'une suite de test**####

On va maintenant créer une suite de test avec firefox que l'on va envoyer à notre serveur Jenkins afin qu'il puisse l'effectuer. 

Télécharger le plugins Selenium IDE pour Firefox et installer le :

    http://www.seleniumhq.org/projects/ide/

Une fois selenium installé, lancer le en allant dans Menu > Outils > Selenium IDE. 

Dans la fenêtre du plugin Selenium IDE, aller dans le volet de gauche et sélectionner "Untitled" puis renommer le en faisait un clique-droit > Propriétés. Ici on va le nommer "navigation" pour le test que l'on va effectuer.

Pour commencer l'enregistrement de notre test on va cliquer sur le bouton rouge en haut à droite. On va ici simuler une simple visite en cliquant sur les liens de la navigation principale du site de test. Cliquer de nouveau sur le bouton rouge pour arrêter l'enregistrement. On enregistre ensuite le test sous forme de suite en allant dans Menu > Fichier > Enregistrer une suite de tests. 

Enregistrer le premier fichier qui est le test à effectué (navigation.html par exemple) puis enregistrer le second qui est la suite de tests à jouer (suite.html).

Sur le bureau on va avoir deux fichiers créés : suite.html et navigation.html

On va envoyer ces fichier au serveur Jenkins :

> scp /Users/"user"/Desktop/suite.html jenkins@jenkins-srv.domain.local:/home/jenkins/selenium/test/ 
> scp /Users/"user"/Desktop/navigation.html jenkins@jenkins-srv.domain.local:/home/jenkins/selenium/test/

Maintenant on peut lancer un build de notre projet.

			
	


