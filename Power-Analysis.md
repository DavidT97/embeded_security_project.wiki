## Montage

<img width="945" height="544" alt="image" src="https://github.com/user-attachments/assets/669c7bb3-e3f7-41fb-9076-49d06cd2ac3f" />
Figure 5 : Montage Power Analysis

Pour observer la courbe de puissance consommé par l’arduino a chaque tentative on utilise la Chipwhisperer Nano. Elle est composée d’une partie de capture et une target qui est une STM32F.
Dans notre cas nous allons utiliser la capture mais la target sera l’arduino et pour cela on a besoin d’accès à sa puissance consommée par la résistance de shunt.
Puis nous avons le Vref qui est une entrée du chipwhisperer et nous permet de savoir à quel état logique est la target en fonction de sa tension de fonctionnement.
Enfin le Trigger qui nous a été donné en tant qu’indice après un long temps de recherche car sans elle impossible d’effectuer des mesures quasi identiques entre chaque tentative.
