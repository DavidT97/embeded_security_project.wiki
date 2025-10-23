# Flash du firmware sur Arduino Uno (AVR/Atmega328P)

---

## Contexte

L'objectif de cette partie est de **flasher le firmware fourni** sur une **Arduino Uno** (ATmega328P) et d'accéder à l'interface série pour continuer l'analyse/attaque. Nous utilisons `avrdude` (fourni par l'Arduino IDE) pour flasher depuis le terminal.

---

## Installation et configuration d'avrdude

`avrdude` est inclus dans l'installation de l’Arduino IDE. Pour pouvoir l’utiliser depuis **n’importe quel terminal**, il faut :

1. Localiser le dossier contenant `avrdude.exe` (ex. `C:\Program Files (x86)\Arduino\hardware\tools\avr\bin`).
2. Ajouter ce chemin à la variable d’environnement **PATH** de Windows.

Si `avrdude` n’est pas trouvé ou si la config est incorrecte, une erreur de type « défaut fichier config » peut apparaître :

<p align="center">
  <img src="https://github.com/user-attachments/assets/a04c4f08-5344-40bd-aad2-e400e34bb7b3" width="800" alt="Figure 1 - Défaut fichier config">
</p>
<p align="center"><em>Figure 1 : Erreur liée au fichier de configuration (chemin non présent dans PATH)</em></p>

La résolution : ajouter le chemin correct à **PATH** puis relancer le terminal.

---

## Flash du firmware

Une fois `avrdude` accessible, la commande utilisée pour flasher notre binaire était la suivante (exemple) :

```bash
avrdude -v -patmega328p -carduino -P COM12 -b115200 -U flash:w:secure_sketch.elf
```
## Connexion série et debugging

Après flash, nous avons utilisé PuTTY (ou tout autre terminal série) pour observer la sortie série à 115200 bauds.

<p align="center"> <img src="https://github.com/user-attachments/assets/57febd7e-d969-4d0d-9554-3d5f941eba57" width="800" alt="Figure 2 - Première connexion PuTTY"> </p> <p align="center"><em>Figure 2 : Première connexion série (aperçu de l'interface)</em></p>

Le message affiché indique que nous ne sommes pas encore au bon endroit (« not on the right track » / message similaire). Il faut donc explorer d’autres options pour trouver la « main entrance ».

## Recherche des broches UART alternatives

La datasheet de l’ATmega328P montre que plusieurs broches peuvent être utilisées pour la communication série selon la configuration (par exemple si des ports logiciels sont configurés). Nous avons donc testé différentes configurations à l’aide d’un adaptateur CH340 (USB↔Série).

<p align="center"> <img src="https://github.com/user-attachments/assets/8dad8f4e-cc88-4463-ab28-4e5eb907c91a" width="700" alt="Figure 3 - Montage CH340"> </p> <p align="center"><em>Figure 3 : Montage CH340 pour interface série sur ATmega328P</em></p>

Après tests, les broches correspondantes ont été identifiées :

TX → 16
RX → 17

## Résultat et observations

En reconnectant la console série sur les bonnes broches, nous avons obtenu une sortie différente — potentiellement utile pour l’analyse.

<p align="center"> <img src="https://github.com/user-attachments/assets/80ce9a2d-366b-4fa0-8ac6-476132572bc5" width="800" alt="Figure 4 - Deuxième connexion PuTTY"> </p> <p align="center"><em>Figure 4 : Deuxième connexion série — affichage d'un message au démarrage (possiblement un hash)</em></p>

À cet endroit, le système demande un mot de passe. C’est le point de départ pour tenter des approches d’exploitation (par ex. attaques par force brute, side-channel, timing, etc.).