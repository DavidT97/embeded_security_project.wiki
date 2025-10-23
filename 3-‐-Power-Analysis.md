
## Montage

<p align="center">
  <img src="https://github.com/user-attachments/assets/669c7bb3-e3f7-41fb-9076-49d06cd2ac3f" width="800">
</p>
<p align="center"><em>Figure 5 : Montage Power Analysis</em></p>

Pour observer la **courbe de puissance consommée par l’Arduino à chaque tentative**, nous utilisons la **ChipWhisperer Nano**.  
Elle est composée d’une **partie capture** et d’une **target** (habituellement une STM32F).

Dans notre cas :
- La **capture** est assurée par la ChipWhisperer,  
- La **target** est remplacée par l’Arduino.

Pour cela, nous devons **mesurer la puissance consommée via une résistance de shunt**.  
Le **Vref**, une entrée de la ChipWhisperer, permet de déterminer l’état logique de la target selon sa tension de fonctionnement.  
Enfin, le **Trigger** (signal de déclenchement) est indispensable pour obtenir des mesures quasi identiques entre chaque tentative.

---

## Configuration

Afin d’utiliser correctement la STM32, il a fallu **passer les pins en haute impédance**.  
Un **firmware en C (.c)** nous était fourni pour cela, mais la ChipWhisperer ne permet pas de flasher directement un fichier `.c` — nous avons donc dû générer un **fichier .hex**.

### Étapes de creation .hex :
1. Copier un **Makefile existant** depuis `simple-serial-base/`
2. Modifier les chemins pour pointer vers notre projet
3. Lancer la commande `make`

<p align="center">
  <img src="https://github.com/user-attachments/assets/e5293e69-f742-4a06-a4f7-860daf93e0cd" width="800">
</p>
<p align="center"><em>Figure 6 : Makefile modifié</em></p>

Une fois la compilation réussie :

<p align="center">
  <img src="https://github.com/user-attachments/assets/0d6aaab8-8f29-4c36-8bc1-e86d5b9c52ab" width="700">
</p>
<p align="center"><em>Figure 7 : Commande <code>make</code> réussie</em></p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/bc02c377-c0d4-43ba-b986-f74e8dbebf33" width="700">
</p>
<p align="center"><em>Figure 8 : Contenu du dossier après compilation</em></p>

Ensuite, dans **Jupyter**, il suffit d’indiquer le **chemin du fichier .hex** et de **programmer la STM32** :

<p align="center">
  <img src="https://github.com/user-attachments/assets/8c4c0549-3636-4845-b4af-1a738f66f6a4" width="600">
</p>
<p align="center"><em>Figure 9 : Programmation réussie de la STM32</em></p>

**Important :** Si l’Arduino est alimenté en même temps que la STM32, la programmation échoue.

---

## Analyse de Consommation

### Analyse caractère par caractère

<p align="center">
  <img src="https://github.com/user-attachments/assets/fd7f5ac0-a6c7-4aff-9d5e-869f51c9201d" width="800">
</p>
<p align="center"><em>Figure 10 : Comparaison caractère par caractère</em></p>

Chaque caractère testé produit un signal distinct.  
Les **signaux identiques** correspondent à des **échecs**, tandis que **celui qui diffère** peut révéler un **caractère correct du mot de passe**.

---

### Référence vide vs caractères ASCII

<p align="center">
  <img src="https://github.com/user-attachments/assets/78ecb563-75d7-4e65-a847-fa07ba0afad4" width="800">
</p>
<p align="center"><em>Figure 11 : Référence vide comparée à tous les caractères ASCII (33–126)</em></p>

Nous avons :
- Capturé une **trace de référence vide**,  
- Testé chaque caractère ASCII,  
- Calculé la **différence entre la trace et la référence** pour identifier les variations de consommation.

---

### Réduction de la fenêtre d’observation

<p align="center">
  <img src="https://github.com/user-attachments/assets/53cfbc21-0d42-4fa0-9c1b-a6d602bd1c56" width="350">
</p>
<p align="center"><em>Figure 12 : Consommation comparée à une référence non valide</em></p>

Ici, on réduit la **fenêtre temporelle** afin de limiter le bruit et d’obtenir un résultat plus cohérent.

---

## Tentatives de Reconstruction du Mot de Passe

<p align="center">
  <img src="https://github.com/user-attachments/assets/5b7982c6-2521-4f3b-b51b-a0200807d52d" width="800">
</p>
<p align="center"><em>Figure 13 : Première tentative pour retrouver le mot de passe</em></p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/076e11fc-adb9-491d-8c62-b250fcce501c" width="800">
</p>
<p align="center"><em>Figure 14 : Tentative par vote pour réduire l’influence du bruit</em></p>

Pour **réduire l’impact du bruit**, chaque caractère a été testé **15 fois**.  
Le caractère dont la variation apparaît le plus souvent est alors considéré comme correct.  
Cette approche permet d’obtenir **plus de caractères justes**, bien que le mot de passe complet ne soit pas encore trouvé.

Pour valider un caractère :
- On compare la consommation entre `mdp-1` et `mdp`.
- Tant que la consommation **augmente**, les caractères sont considérés **corrects**.
- Si elle **stagne**, le caractère ajouté est probablement **incorrect**.

---

## Problèmes rencontrés

<p align="center">
  <img src="https://github.com/user-attachments/assets/f14570b6-2d73-4f4e-87b3-16cae814ac39" width="800">
</p>
<p align="center"><em>Figure 15 : Incohérences dans les signaux capturés</em></p>

Lors de l’analyse, il est apparu que **le signal de référence (Figure 11)** n’était **pas stable**.  
Certaines courbes diffèrent sensiblement, ce qui empêche de déterminer **quelle courbe correspond réellement au bon caractère**.  

Pour fiabiliser la méthode, il serait nécessaire :
- D’**isoler la cause** de ces variations,  
- De **stabiliser le signal du trigger**,  
- Et éventuellement de **moyenner les traces** pour réduire le bruit.

---
## Gravité de l'attaque
<p align="center">
 <img src="https://github.com/user-attachments/assets/34848675-7de1-4705-abb2-5fe272ce2a85" width="800" />
</p>
<p align="center"><em>Figure 16 : Score du NIST</em></p>

### Metrics utilisées

| Metric | Valeur | Description |
|--------|--------|-------------|
| **Attack Vector (AV)** | Physical (P) | L'attaquant doit avoir un accès physique à l'appareil. |
| **Attack Complexity (AC)** | Low (L) | L'attaque peut être réalisée sans conditions particulières. |
| **Privileges Required (PR)** | None (N) | Aucun privilège n'est requis pour exploiter la vulnérabilité. |
| **User Interaction (UI)** | None (N) | Aucune interaction de l'utilisateur n'est nécessaire. |
| **Scope (S)** | Unchanged (U) | L'impact est limité à l'Arduino Uno. |
| **Confidentiality Impact (C)** | High (H) | La vulnérabilité permet d'accéder à des informations sensibles. |
| **Integrity Impact (I)** | None (N) | Il n'y a pas d'impact sur l'intégrité des données. |
| **Availability Impact (A)** | None (N) | Il n'y a pas d'impact sur la disponibilité du système. 


- **Score CVSS v4.0 : 4.1** 

### Remarques

- L'accès physique reste requis pour exploiter cette vulnérabilité.  
- La confidentialité est le seul impact critique identifié (C = High).  
- L'intégrité et la disponibilité ne sont pas affectées.  
- Pour augmenter la précision, on pourrait ajouter les **Temporal Metrics** et les **Environmental Metrics** correspondant au contexte exact de déploiement.  

***

## Conclusion

Cette expérimentation met en évidence :
- La **puissance du side-channel power analysis**,  
- Mais aussi la **sensibilité du processus aux variations matérielles et électriques**.

Un travail d’optimisation du montage et du traitement du signal reste nécessaire pour parvenir à une extraction complète et fiable du mot de passe.
