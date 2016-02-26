### **JMeter dans Jenkins**

#### **1. Installation de JMeter**

Télécharger l’archive de jmeter  [http://apache.mirrors.tds.net//jmeter/binaries/apache-jmeter-2.13.tgz](http://apache.mirrors.tds.net//jmeter/binaries/apache-jmeter-2.13.tgz)

Décompresser sur le poste local

Récupérer l’archive et décompresser sur le serveur linux avec les commandes

> wget -O /opt/ [http://apache.mirrors.tds.net//jmeter/binaries/apache-jmeter-2.13.tgz](http://apache.mirrors.tds.net//jmeter/binaries/apache-jmeter-2.13.tgz)
> 
>    tar -xvzf /opt/apache-jmeter-2.13.tgz

Tester l’installation sur le serveur distant avec la commande

> /opt/apache-jmeter-2.13/bin/jmeter

Toujours sur le serveur distant, on ajoutera des plugins pour JMeter qui améliore les rendus des graphiques, etc…

#### **2. Installation de plugins JMeter **

Les plugins sont téléchargeables via ce lien

    http://jmeter-plugins.org

Dans notre cas j’ai ajouté les plugins ‘Extras Set’ et ‘Extras with Libs Set’.

Ajouter des plugins à JMeter consiste à prendre les fichiers qui se situent dans lib/ext du plugin téléchargé, puis de les placer dans /opt/apache-jmeter-2.13/lib/ext sur le serveur distant.

Les plans de tests seront crées sur le poste local en lançant le fichier jar de Apache JMeter qui possède une interface graphique.

Les plans de tests seront joués par Apache JMeter en passant par Jenkins sur le serveur distant.

Créer les scénarios sur windows avec Apache Jmeter

#### **3. Créer un plan de test avec Apache JMeter **

Un exemple est donné à cette url :

    http://blog.netapsys.fr/jmeter-creation-et-execution-de-jeu-de-test/

Après création et exécution du plan de test pour vérifier qu’il correspond à ce que l’on attend, cliquer sur Fichier puis Enregistrer sous… pour obtenir un fichier au format jmx. Il suffit ensuite de le transférer sur le serveur distant dans le dossier souhaité (ici on préfèrera le placer dans le workspace de notre Jenkins).

#### **4. Installer et configurer Jenkins Performance Plugin**

Ce plugin permet de publier les résultats de plans de tests Apache JMeter sous forme de graphiques. Il est disponible dans l’administration de Jenkins via la gestion des plugins.

Dans le projet Jenkins à builder, cliquer sur Configurer, puis cliquer sur la liste ‘Ajouter une action après le build’, et enfin sélectionner ‘Publish Performance test result report’.

Dans le champ Performance report renseigner le chemin du fichier où seront exportés les résultats.

Dans Select mode, choisissez le mode de fonctionnement du plugin. Pour ma part j’utilise Error Treshold, qui entrainera un échec du build si il y a un pourcentage d’erreur supérieur à 1% (renseigner 1 dans le champ Failed).

Enfin je coche la case ‘Performance Per Test Case Mode’ qui me permet de différencier les requêtes sur le graphique généré après le build.

Puis cliquer sur ‘Sauver’ pour valider les changements.

#### **5. Configuration du build**

On va modifier notre build pour qu’il lance JMeter.

Dans le fichier build.xml, ajouter une target JMeter :

     <target name="jmeter">
        <exec logoutput="true" dir="${project.basedir}/jmeter" command="/opt/apache-jmeter-2.13/bin/jmeter -n -t ${project.basedir}/jmeter/testplan.jmx -l ${project.basedir}/jmeter/results.jtl" escape="false" />
     </target>

Cette target créer un fichier de log jmeter.log dans /path/to/jenkins/worspace/jmeter/ après exécution de la commande jmeter -n -t /path/to/testplan/testplan.jmx qui lance notre plan de test ‘testplan.jmx’ crée précédemment. Les résultats seront générés dans un fichier au format .jtl dans le dossier spécifié.

On peut lancer le build. Après son exécution, un lien ‘Performance Trend’ apparait sur le menu à gauche du Projet qui dirige vers le rapport de tests JMeter.