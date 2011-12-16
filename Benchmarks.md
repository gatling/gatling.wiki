Gatling is brand new, but why would you choose it? After all, there are lots of tools out there that are well known: JMeter, LoadUI, The Grinder, Tsung, etc.

On this page, we will provide data that shows why we made Gatling, and why we think you should use it.

## The Test Case

## Gatling vs JMeter















II. Test

Nous disposons de deux machines similaires. L’une héberge l’application à tester, l’autre est utilisée pour l’outil de test de charge.
CPU Intel Xeon à 2.80Ghz quadri-core hyperthreadé
RAM 6 Go

Application téstée
Nous testons une application de banque en ligne disponible elle aussi sur github développée en Java (Spring, Hibernate, etc.) et déployée sur un Tomcat 6.
Tomcat est lancé via les options suivantes :

-XX:+UseThreadPriorities 
-XX:ThreadPriorityPolicy=42
-Xms512M
-Xmx512M
-Xmn100M
-Xss128k
-XX:+HeapDumpOnOutOfMemoryError
-XX:+AggressiveOpts
-XX:+OptimizeStringConcat
-XX:+UseFastAccessorMethods
-XX:+UseParNewGC
-XX:+UseConcMarkSweepGC
-XX:+CMSParallelRemarkEnabled
-XX:SurvivorRatio=8
-XX:MaxTenuringThreshold=1
-XX:CMSInitiatingOccupancyFraction=75
-XX:+UseCMSInitiatingOccupancyOnly



Scénario
Notre scénario simule un client se connectant au site, consultant ses comptes, diverses pages puis effectuant des virements. Le script est Gatling est ici (http://pastebin.com/57q0uYv7), nous vous faisons grâce de la version JMeter qui fait tout de même 740 lignes.
En résumé, il dure en moyenne 320s (nous introduisons des valeurs d’attente aléatoires) et nous simulons 1200 utilisateurs répartis sur une rampe de 300 secondes, soit 4 nouveaux utilisateurs chaque seconde.



III. Jmeter

JMeter est un projet Apache actuellement en version 2.5. Il est largement utilisé pour faire des tests de performances et propose un GUI très complet (trop ?).

Nous lançons donc le test défini sur JMeter.
Aucune erreur à remarquer, notre application tient le coup. Jusqu’ici JMeter a l’air de plutôt bien s’en sortir aussi : il a injecté jusqu’à 400 requêtes par seconde.


Oui mais voilà, la durée de ce test ne correspond pas à ce que l’on en attend.
Résumons, nous avons une rampe de 300 secondes. Le dernier utilisateur devrait donc être créé au bout de ce laps de temps. Le scénario que suit cet utilisateur dure 320s. L’ensemble devrait donc durer 620s. Il faut ajouter à cela le temps passé par à attendre la réponse du serveur pour chaque requête. Voici comment nous l’éstimons :
 	
Nombre d’iterations	Temps de réponse moyen (en ms)	Temps total moyen d’attente (en ms)
HTTP Request - Login GET	1	2	2
HTTP Request - Authenticating	1	4	4
HTTP Request - Home	1	20	20
HTTP Request - Operations details	12	10	120
HTTP Request - Operations data	12	5	60
HTTP Request - Cards details	12	8	96
HTTP Request - Cards data	12	4	48
HTTP Request - Cards pending details	12	8	96
HTTP Request - Cards pending data	12	4	48
HTTP Request - Transfers details	12	5	60
HTTP Request - Transfers data	12	8	96
HTTP Request - Transfer perform	12	7	84
HTTP Request - Transfer performing	12	28	336
HTTP Request - Logout	1	1	1
Total
1071



Le test JMeter devrait donc durer 300 + 320 + 1 =~ 621 secondes (~10min21s).

Dans un même temps, nous monitorons la JVM à l’aide de VisualVM.
VisualVM nous permet de voir l’état en temps réel de différentes ressources, notamment l’utilisation du processeur, la mémoire et bien d’autres...

Le processeur est utilisé aux alentours des 20%


	L’utilisation de la mémoire par JMeter

Pour finir JMeter par du principe que 1 utilisateur = 1 thread, on se trouve donc avec plus de 1200 threads lancés sur notre JVM.

Revenons maintenant au temps mis en pratique par JMeter pour éxécuter notre scénario.
La première requête est éxécutée à :

Sample Start: 2011-09-30 14:20:56 CEST

Puis la dernière à :

Sample Start: 2011-09-30 14:34:51 CEST

Le calcul est simple, la durée du scénario en pratique est donc de 13 minutes 55 secondes.
Nous avions calculé un temps théorique de 10 minutes 33 secondes, ce qui nous donne une différence de près de 5 minutes de retard sur l’éxécution du scénario.

Nous tirerons des conclusions dans la dernière partie avec une comparaison des résultats de Gatling.


IV. Gatling

Nous avons déjà présenté Gatling en début d’article, nous passons directement aux résultats du même test lancé précédemment sur JMeter.

	 	 	
Iterations
Response time average (in ms)	Iterations * Response time average (in ms)
Request Transfers data	
12
6.68
80.2
Request Home	
1
19.38
19.38
Request Cards data	
12
2.92
35.01
Request Authenticating	
1
3.25
3.25
Request Login GET	
1
2.65
2.65
Request Transfers details	
12
4.92
59.01
Request Transfer performing	
12
28.87
346.48
Request Logging out	
1
0.33
0.33
Request Cards details	
12
7.84
94.03
Request Transfer perform	
12
6.81
81.72
Request Cards pending data	
12
2.96
35.52
Request Operations details	
12
9.18
110.14
Request Cards pending details	
12
6.97
83.6
Request Operations data	
12
3.71
44.55
Total
995.87



Etant donné la configuration du scénario et la durée des temps de pause, nous nous retrouvons avec une durée théorique de :
300 (rampe) + 320 (pause due au scénario) + 0,9 (moyenne du temps de réponse des requêtes)
= 620,9 secondes = ~10 minutes 21 secondes

Avant de passer à la durée pratique de notre test, voici les mêmes graphiques présentés auparavant pour JMeter, montrant différentes courbes d’utilisation des ressourece ainsi que le nprotocolombre de transactions par seconde.


L’on voit nettement que l’utilisation du processeur est vraiment infime de l’ordre de 5% en moyenne. L’on voit cependant un pic de suite après le lancement de Gatling au niveau de l’utilisation du processeur (mais qui reste assez faible cependant), car Gatling charge le scénario et le construit. Pour finir, le processeur est de nouveau assez utilisé lors de la fin pour générer des statistiques.

La mémoire, quant à elle, est très faiblement utilisée. 256Mb sont largement suffisants pour faire tourner Gatling. Sur la fin la mémoire est beaucoup plus utilisée, encore une fois pour la génération des statistiques. A noter qu’on peut indiquer à Gatling de ne pas générer les statistiques avec un paramètre système à lui rajouter lors du lancement “-DNoStats=true”.
Les statistiques peuvent être regénérer plus tard à l’aide du fichier “simulation.log” et le paramètre “-DOnlyStats=true”.

Gestion des threads par Gatling

Nombre de requêtes par seconde.


Maintenant, revenons sur le calcul de la durée de temps mis en pratique par Gatling.
Lorsqu’on regarde la première ligne du rapport de résultat fourni par Gatling (le fichier “simulation.log”), on voit :

[...] Request Login GET	2011-09-30 12:37:37 [...]

On a donc l’heure de début de notre test, puis l’on récupère ensuite la dernière ligne de ce même fichier :

[...] End of scenario		2011-09-30 12:47:58 [...]

La différence entre ces deux instants nous donne une durée de 10 minutes et 21 secondes (les millisecondes n’étant pas présentes).
Les chiffres parlent d’eux-même !
Avec Gatling nous avons le durée pratique qui atteint la durée théorique de notre test.