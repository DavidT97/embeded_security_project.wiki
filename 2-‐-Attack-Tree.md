# Stratégie d'attaque 

## Contexte et objectif

Pour commencer, il faut **définir une stratégie d'attaque** claire.  
Deux approches principales s'offrent à nous :

- **Fault Injection (FI)** — provoquer des erreurs matérielles ou logicielles (ex. glitchs, variations d'alimentation) pour modifier le comportement du device,  
- **Power Analysis (PA)** — observer la consommation électrique pour en déduire des informations secrètes.

Avant de choisir définitivement, nous effectuons des **tests exploratoires** afin de mieux comprendre les réponses du système cible.

<p align="center">
  <img width="900" alt="Identification (1)" src="https://github.com/user-attachments/assets/311b5f0d-a2fa-46b5-9d09-b53707e26e62" />
</p>
<p align="center"><em>Attack Tree : Définition de la méthode d'attaque</em></p>

> Notre but : **récupérer le secret** qui est caché à l'intérieur de l'Arduino.