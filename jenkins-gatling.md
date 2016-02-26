
### **Gatling dans Jenkins**

#### **1. Installation**

Récupérer le bundle Gatling à l’url suivante :

https://repo1.maven.org/maven2/io/gatling/highcharts/gatling-charts-highcharts-bundle/2.1.7/gatling-charts-highcharts-bundle-2.1.7-bundle.zip

Installer Gatling sur le poste en local puis sur le serveur où est installé Jenkins.

Sur le serveur distant, aller dans gatling-charts-highcharts-bundle-2.1.7/conf, puis dans gatling.conf modifier le paramètre  outputDirectoryBaseName et le modifier en fonction du dossier où vous souhaiter générer les rapports et le préfixe à donner au dossier qui va le contenir.

#### **2. Création d’un plan de test**

Créer un test sur Windows en lançant gatling-charts-highcharts-bundle-2.1.7/bin/recorder.bat, renseigner les champs nécessaires dont le port utilisé par Gatling (exemple 8000).

Modifier les paramètres du proxy du navigateur utilisé pour que Gatling intercepte les requêtes. Exemple dans Chrome, Aller dans Paramètres, cliquer sur Afficher les paramètres avancés… ,cliquer sur Modifier les paramètres du proxy, puis cliquer sur Paramètres réseau. Reste à renseigner les paramètres du proxy.

Dans la partie Serveur proxy, cochez la case “Utiliser un serveur proxy pour votre réseau local….”

Puis renseigner 127.0.0.1 dans Adresse et 8000 dans Port (pour rappel le port a été configuré dans le recorder de gatling).

Revenir sur le recorder, puis cliquer sur Start. Effectuer le scénario à tester sur le site puis cliquer sur Stop and Save. Un test (fichier .scala) est alors généré dans gatling-charts-highcharts-bundle-2.1.7/user-files/simulations/

#### **3. Génération du rapport dans Jenkins**

Placer le test dans $GATLING_HOME/user-files/simulations/ dans l’installation de gatling distante

Lancer bin/gatling.sh, le rapport version html est désormais disponible dans $GATLING_HOME/results

Créer une commande dans build.xml pour aller récupérer le contenu du rapport HTML puis publier ce rapport à l’aide du plugin HTML reports. Exemple :

<exec logoutput="true" dir="${project.basedir}/${source}/builds/logs" command="sh /opt/gatling/bin/gatling.sh -s RecordedSimulation" escape="false" />

<exec command="mv ${project.basedir}/${source}/builds/gatling/result-* ${project.basedir}/${source}/builds/gatling/results" escape="false" />

Pour afficher correctement le rapport HTML, il faut aller dans Administrer Jenkins >> Console de script et exécuter la commande

> System.setProperty(“hudson.model.DirectoryBrowserSupport.CSP”, “”)

Sinon les headers vont bloquer les js et autres contenus dynamiques (problème dû au plugin HTML Publisher Plugin).