## Flash Firmware

Dans cette première partie le but a été de flasher le firmware donné pour le projet sur notre board Arduino Uno, pour ce faire on a dû effectuer l'installation de avrdude qui lui était disponible dans les outils Arduino IDE déjà disponible sur l'ordinateur.

La seule démarche à faire pour l'utiliser librement dans le terminal fut de configurer son chemin d'accès dans le path des variables environnement Windows.

Au départ une erreur comme celle visible sur la _Figure 1_ survenait.
<div align="center">
<img width="945" height="203" alt="image" src="https://github.com/user-attachments/assets/a04c4f08-5344-40bd-aad2-e400e34bb7b3" />


<i>Figure 1 : Défaut fichier config</i></div>

Pour la résoudre on a dû configurer le fichier de configuration dans le path windows également.

<div align="center">
<img width="945" height="193" alt="image" src="https://github.com/user-attachments/assets/57febd7e-d969-4d0d-9554-3d5f941eba57" />


<i>Figure 2 : Première connexion serial PuTTY</i></div>

Finalement le flash du firmware s'est bien déroulé, grâce à PuTTY (à 115200 bauds) on peut voir un aperçu de l'interface série sur la _Figure 2._

Le message obtenu nous indique qu'on n'est pas sur la bonne voie. Pour avancer on va donc devoir chercher le « _main entrance »._

Sur l'Atmega328P plusieurs autres pins peuvent être utilisé pour de l'interface serial selon la datasheet, on va donc chercher en testant chaque configuration de pin possible et voir si on a un résultat.

<div align="center">
<img width="783" height="450" alt="image" src="https://github.com/user-attachments/assets/8dad8f4e-cc88-4463-ab28-4e5eb907c91a" />


<i>Figure 3 : CH340 montage série sur ATMega328P</i></div>

Finalement on a trouvé les pins correspondant, TX 🡪 16 et RX 🡪 17.

<div align="center">
<img width="945" height="385" alt="image" src="https://github.com/user-attachments/assets/80ce9a2d-366b-4fa0-8ac6-476132572bc5" />


<i>Figure 4 : Deuxième connexion serial PuTTY</i></div>


Sur la _Figure 4_ on peut apercevoir au démarrage un petit message qui est peut-être une information hasher.

A cet endroit on a une demande de mot de passe, à partir de là on peut tenter une approche pour essayer d'exploiter une éventuelle faille sur le système de mot de passe.