# Contre-mesures

---

## Contexte

Comme observé précédemment, il est possible d'extraire certains caractères du mot de passe via une analyse de la consommation (power analysis). Bien que l'attaquant puisse récupérer des informations, **le temps nécessaire et la complexité peuvent déjà constituer une barrière dissuasive**.

On étudie donc ici des contre-mesures réalisables majoritairement côté software, avec quelques pistes hardware. L'objectif est de réduire l'information divulguée par la puissance consommée et d'augmenter la difficulté d'attaque.

---

## Idée générale de la contre-mesure

### Approches possibles
- **Software**
  - Limiter le nombre de tentatives par intervalle de temps (rate-limiting / lockout).
  - Éviter les sorties rapides/branchées conditionnelles `if` qui varient en durée d'exécution selon le caractère testé.
  - Rendre le temps d'exécution et la consommation indépendants des caractères testés (exécution constante).
- **Hardware**
  - Génération de clés d'établissement de session (mutual auth / chiffrement des échanges).
  - Verrouillage physique/accès conditionnel, etc.

### Ce que nous appliquons ici
Nous implémentons une **mesure software simple mais efficace** : remplacer le `if`-qui-sort-rapide (retour anticipé dès qu’un caractère est faux) par une **boucle for** qui parcourt systématiquement tous les caractères et effectue toujours le même nombre d'opérations avant de décider si le mot de passe est correct.  
Le but : **uniformiser la consommation énergétique** et le temps d'exécution indépendamment du caractère testé.

---

## Résultats expérimentaux

### Caractère par caractère (après patch)

<p align="center">
  <img src="https://github.com/user-attachments/assets/c6feef1c-a3cc-4c3b-bc81-9fb37419f1d1" width="800" alt="Figure 16 - Caractère par caractère après patch">
</p>
<p align="center"><em>Figure 16 : Comparaison caractère par caractère après application du patch</em></p>

Après application du patch, les tentatives sur chaque caractère produisent des réponses **quasi identiques**.  
Cette homogénéité complique grandement l'analyse par puissance consommée : il n'y a plus de signal distinctif qui permette de repérer facilement le(s) caractère(s) correct(s).

---

### Référence vs mot de passe partiel (après patch)

<p align="center">
  <img src="https://github.com/user-attachments/assets/9e9f8762-ee9d-4ca7-b525-9bdd40e9ab00" width="800" alt="Figure 17 - Référence vs mot de passe partiel après patch">
</p>
<p align="center"><em>Figure 17 : Trace de référence (mot de passe invalide) vs trace avec partie du mot de passe correcte — après patch</em></p>

Ici on compare :
- une **trace de référence** avec un mot de passe entièrement invalide,  
- une **trace** contenant une partie du mot de passe correcte.

Le tracé montre que **les deux courbes sont quasiment identiques**, confirmant l'efficacité du patch pour masquer l'information exploitable par attaque par canal auxiliaire.

---

## Principes du patch
- Remplacer les retours rapides (`return` dès qu’un caractère est faux) par une **exécution complète** qui traite tous les octets du mot de passe.
- Générer un résultat **seulement à la fin** (par exemple un drapeau boolean calculé après la boucle).
- Utiliser des opérations indépendantes des données (constant-time) pour éviter les micro-variations de consommation liées aux instructions conditionnelles.

### Implémentation
```c
// Early-exit, character-by-character comparison
bool early_exit_compare(const char *attempt) {
  size_t pass_len = sizeof(PASSWORD) - 1; // exclude terminating NUL
  bool valid = true; //Variable d'état pour le mot de passe
  for (size_t i = 0; i < pass_len; ++i) {
    /*Serial.print("Character from password: '");
    Serial.print(PASSWORD[i]);
    Serial.print("', attempt: '");
    Serial.print(attempt[i]);
    Serial.println("'");*/
    // if attempt ended early or characters differ -> fail immediately
    if (attempt[i] == '\0') valid = false;
    if (attempt[i] != PASSWORD[i]) valid = false;
    //delayMicroseconds(50);
  }
  if (!valid) {
    return false;
  }
  // ensure attempt has no extra characters
  return true;
}

```
Sur la section code du projet Github vous retrouverez toutes les informations concernant ce code ainsi que celui utilisé pour l'attaque du mot de passe.

***

## Autre Vecteur d'Attaque

<p align="center">
  
 <img width="800" alt="Identification (2)" src="https://github.com/user-attachments/assets/5220ad11-5d6d-4f63-b03a-a01e0ec6c215" />

</p>
<p align="center"><em>Figure 18 : Attack Tree en réponse à la contre-mesure</em></p>

Après avoir implémenter la contre mesure c'est devenu beaucoup plus difficile de repérer des pics de consommation. Le plus simple cette fois ci serait de changer de méthode pour essayer d'implémenter un **Fault Injection** qui permettrait de bypass le mot de passe et ensuite d'aller le modifier ou copier, puis de récupérer par la même occasion le secret à l'interieur.

