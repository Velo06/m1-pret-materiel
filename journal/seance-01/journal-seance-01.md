# Journal de la séance 1 : HTML, CSS et Bootstrap

|  |  |
| :---- | :---- |
| **Numéro ETU** | ETU003269 |
| **Nom et prénom** | HANTANIRINA Velo Mbolatiana |
| **Date** | 22/12/2026 |
| **Durée réelle** |  |
| **Dépôt public** | https://github.com/Velo06/m1-pret-materiel.git |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md` |
| **Dernier commit** |  |

---

## 1\. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence | 1 | 2 | 3 | 4 |
| :---- | :---- | :---- | :---- | :---- |
| Structure d'une page HTML | ☐ | ☐ | x | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐ | x |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | x | ☐ |
| Grille Bootstrap | ☐ | x | ☐ | ☐ |
| Tests responsive | ☐ | x | ☐ | ☐ |

---

## 2\. Journal des étapes

Une ligne par étape, remplie pendant le travail.

| Heure | Partie | Actions réalisées | Difficulté rencontrée | Solution trouvée |
| :---- | :---- | :---- | :---- | :---- |
| 07:45 | 1 | Remplir les trous dans liste.html | Oublier certaines informations pour remplir les trous | Regarder des anciennes pages html |
| 08:04 | 2 | Remplir les champs vides du formulaire |  |  |
| 08:20 | 3 | Habiller avec bootsatrap | Incomprehension et manque de vision du resultat attendu | demander une illustration a l'IA |
| 09:00 | 4 | Tester le responsive  |  |  |
| 09:13 | 5 | Construire detail.html |  |  |
|  | 6 |  |  |  |

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse : meta viewport sert a dimensionner la page html par rapport a la largeur de l'ecran. Separer thead et tbody permet de distinguer facilement les donnees de l'entete du tableau 

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse : La difference entre id et name c'est que id est utiliser pour associer un input a un label tandis que name sert a identifier un champ au serveur. name servira a PHP

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse : La navigation se replie en dessous de 992px. C'est le navbar-expand-lg qui commande ce seuil

---

## 3\. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

### Échange n° 1

- **Partie / niveau** :  Partie 1
- **Essai seul avant le prompt** (durée, résultat) :  3 min
- **Prompt envoyé** :  à quoi sert `meta viewport` ?
- **Réponse retenue** (résumé)  :  Elle indique au navigateur mobile (et aux vues réduites) comment dimensionner et mettre à l’échelle la page par rapport à la largeur physique de l’écran. Sans elle, beaucoup de navigateurs mobiles simulent un écran bureau large (souvent ~980 px) puis dézooment, ce qui rend le texte minuscule et casse les media queries CSS.
- **Réponse rejetée ou modifiée** :  
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) :  
- **Apprentissage** (une phrase, avec vos mots) : j'ai donc appris a quoi sert reellement meta viewport dans une page html

### Échange n° 2

- **Partie / niveau** :  Partie 3
- **Essai seul avant le prompt**:  6 min
- **Prompt envoyé** :  donnez moi une illustration de cette navigation demandee (bootstrap): Barre responsive avec marque, 2 liens, bouton de repli sur mobile, lien de la page courante visible
- **Réponse retenue**:  l'IA m'a renvoye 2 apercus visuels en plaintext (sur ecran large  >= lg et sur mobile < lg)
- **Réponse rejetée ou modifiée**, avec la raison :  
- **Vérification effectuée**:  revue de la documentation de bootstrap selon le visuel fourni par l'IA, implementation du code, puis test dans le navigateur
- **Apprentissage**: il faut comprendre et avoir une vision pour pouvoir proceder a quelque chose

### Échange n° 3

- **Partie / niveau** : Partie 6 
- **Essai seul avant le prompt** :  10 min
- **Prompt envoyé** :  je veux ajouter une fonction js pour basculer le corps d'une page html en mode sombre avec data-bs-theme="dark", comment l'appliquer dans la fonction: function basculer() {
        var mode = document.getElementsByTagName("body");
    
    }
- **Réponse retenue** :  explication de mon erreur document.getElementsByTagName("body") par rapport au resultat attendu, puis generation de quelques alternatives pour la fonction basculer()
- **Réponse rejetée ou modifiée** :  
- **Vérification effectuée** :  test dans le navigateur
- **Apprentissage** : 

*(Dupliquez le bloc autant de fois que nécessaire.)*

---

## 4\. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l'éviter |
| :---- | :---- | :---- | :---- |
|  |  |  |  |

---

## 5\. Défi de niveau 3 (si réalisé)

- **Défi choisi** (A, B, C ou D) :  A
- **Démarche suivie** :  ajout bouton mode sombre dans liste.html, creation de la fonction basculer tout en bas de la page, demander de l'aide a l'IA, rectification de la fonction, test dans le navigateur, application du theme sombre dans les autres pages html
- **Résultat** (captures dans `journal/seance-01/captures/`) :  light.png, dark.png
- **Limites constatées** :

Pour le défi C (Tailwind), complétez la comparaison :

| Critère | Bootstrap | Tailwind |
| :---- | :---- | :---- |
| Nombre de classes sur la page liste |  |  |
| Lisibilité du HTML |  |  |
| Rapidité pour obtenir un premier résultat |  |  |
| Liberté de personnalisation |  |  |

---

## 6\. Auto-évaluation finale (sans IA, de mémoire)

**1\. Quatre balises sémantiques de structure et leur rôle**

**2\. Pourquoi associer `label` et champ avec `for` et `id` ?**

**3\. Effet de `col-md-6` à 500 px, puis à 900 px**

**4\. Différence entre `container` et `container-fluid`**

**5\. Priorité entre `style.css` et Bootstrap pour une même propriété**

**6\. Intérêt et coût d'un framework CSS**

---

## 7\. Bilan

- **Une notion maintenant claire** :  
- **Une notion encore floue** :  
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) :  
- **Part du travail assistée par l'IA** (estimation en %) :  
- **Question à poser en début de séance 2** :

### Niveau perçu après la séance

| Compétence | 1 | 2 | 3 | 4 |
| :---- | :---- | :---- | :---- | :---- |
| Structure d'une page HTML | ☐ | ☐ | ☐ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☐ | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☐ | ☐ |
| Tests responsive | ☐ | ☐ | ☐ | ☐ |

---

## 8\. Liste de contrôle avant rendu

- [ ] Pages validées sans erreur  
- [ ] Numéro ETU renseigné en tête de journal  
- [ ] Journal placé dans `journal/seance-01/` du dépôt public  
- [ ] Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`  
- [ ] Sources placées dans `seance-01/`, commits poussés  
- [ ] Tag `seance-01` créé et poussé