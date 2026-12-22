# Journal de la séance 1 : HTML, CSS et Bootstrap

| | |
|---|---|
| **Numéro ETU** | ETU003192|
| **Nom et prénom** | RANDRIANOELY RATISBONNE Ioty Fitahiana |
| **Date** | 21/12/2026 |
| **Durée réelle** | |
| **Dépôt public** | https://github.com/IotyRandrianoely/m1-pret-materiel|
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md` |
| **Dernier commit** | |

---

## 1. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☒ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☒ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☒ | ☐ | ☐ |
| Grille Bootstrap | ☐ | ☒ | ☐ | ☐ |
| Tests responsive | ☒ | ☐ | ☐ | ☐ |

---

## 2. Journal des étapes

Une ligne par étape, remplie pendant le travail.

| Heure | Partie | Actions réalisées | Difficulté rencontrée | Solution trouvée |
|---|---|---|---|---|
| 21:30 | 1 | Remplissage des champs & réponse aux questions dans le journal | Oubli de l'utilité de `meta viewport` | Rappel par IA |
| 21:42 | 2 | Remplissage de champs pour le formulaire | Réponse aux questions dans le journal | Vérification des attributs `type`, `name` et `required` |
| 21:55 | 3 | Habillage Bootstrap sur `liste.html`, `formulaire.html` et `detail.html` | Marque commentée, `value="VP-001"` dupliqué, `aria-current` mal placé | Décommenter `navbar-brand`, distinguer les `value`, aligner `active` / `aria-current="page"` |
| 22:25 | 4 | Tests responsive (360, 768, 1280 px) et captures dans `journal/seance-01/captures/` | Dimensions inversées au début puis bouton « Voir » rogné à 360 px | Corriger largeur/hauteur DevTools, ajouter `table-sm` et `text-nowrap` |
| 22:40 | 5 | Création de `detail.html` (carte équipement, badge état, bouton emprunter, historique) | Garder la même barre de navigation et le même pied de page | Réutiliser le squelette Bootstrap des pages précédentes |
| 22:55 | 6 | Défi A : bouton `#themeToggle`, bascule `data-bs-theme="dark"` et `localStorage` | Pied de page qui ne suivait pas toujours le changement de thème | Ajouter `bg-body-tertiary` sur `<footer>` et dupliquer le script sur les 3 pages |

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse : meta viewport adapte la taille de la page a la taille de l'ecran. on separe thead et tbody pour bien separer le titre du contenu general de la table 

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse : id c'est pour l'identificattion d'un champ de facon unique et name c'est pour recupere les donnees

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse :la nav se replie sous 992 px, c'est navbar-expand-lg qui fixe

---

## 3. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

### Échange n° 1

- **Partie / niveau** : 3/2
- **Essai seul avant le prompt** (durée, résultat) : 30 min/ pas finin la partie mobile mais juste navbar 
- **Prompt envoyé** : Vérification de la conformité de ma <nav> par rapport au cahier des charges et explication du fonctionnement de Bootstrap à ce stade.
- **Réponse retenue** (résumé) :utiliser le couple data-bs-target="#monMenu" / id="monMenu" avec navbar-expand-lg et collapse pour gérer l'affichage responsive.
- **Réponse rejetée ou modifiée**, avec la raison :
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) : test sous 992 px 
- **Apprentissage** (une phrase, avec vos mots) :Une barre de navigation responsive avec Bootstrap repose sur l'association entre les classes de mise en page (navbar-expand-lg, navbar-brand, active) et le lien data-bs-target / id qui connecte le bouton hamburger au menu repliable sur mobile.

### Échange n° 2

- **Partie / niveau** : 3/2 (Point 2 - Mise en page)
- **Essai seul avant le prompt** : 10 min / `<main>` sans conteneur ni marges
- **Prompt envoyé** : ajout d'un conteneur centré et de marges verticales cohérentes
- **Réponse retenue** : `container my-4` sur `<main>` et `container` dans `<footer>`
- **Réponse rejetée ou modifiée** : pas de colonne centrée forcée sur toutes les pages pour garder le même alignement
- **Vérification effectuée** : relecture du centrage horizontal et de l'espacement haut/bas
- **Apprentissage** : `container` aligne les sections entre elles et `my-*` / `mt-*` gèrent l'aération sans CSS manuel



### Échange n° 3

- **Partie / niveau** : 3/2 (charges 3 & 4 - Tableau et actions)
- **Essai seul avant le prompt** : 10 min / tableau brut et liens simples
- **Prompt envoyé** : habillage du tableau avec rayures, survol, pastilles d'état et bouton « Voir » contour bleu
- **Réponse retenue** : `table-striped table-hover`, `.badge.text-bg-*`, `btn btn-sm btn-outline-primary`
- **Réponse rejetée ou modifiée** : aucun
- **Vérification effectuée** : vérification des couleurs d'état (vert, orange, rouge) et du débordement horizontal
- **Apprentissage** : les classes utilitaires de tableau et de badge suffisent pour distinguer les statuts visuellement


### Échange n° 4

- **Partie / niveau** : 3/2 (charges 5, 6 & 7 - Formulaire, bouton et pied de page)
- **Essai seul avant le prompt** : 15 min / champs sans classes Bootstrap et valeurs dupliquées
- **Prompt envoyé** : stylage du formulaire, dates côte à côte dès `md`, bouton plein et pied de page discret
- **Réponse retenue** : `form-control`, `form-select`, `row g-3` + `col-md-6`, `btn btn-primary w-100`, `border-top py-3 mt-5 text-center text-muted small`
- **Réponse rejetée ou modifiée** : pas de CSS personnalisé dans `style.css` pour respecter la règle de la partie 3
- **Vérification effectuée** : contrôle des attributs `for`/`id`, `name` et des valeurs du `<select>`
- **Apprentissage** : combiner `row` et `col-md-6` permet d'empiler sur mobile puis d'aligner deux champs côte à côte dès `md`
*(Dupliquez le bloc autant de fois que nécessaire.)*

---
## 4. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l'éviter |
|---|---|---|---|
| `<script>` placé entre `</head>` et `<body>` / hors flux | Mauvais placement de la balise `<script>` dans le document HTML | Déplacer `bootstrap.bundle.min.js` en fin de `<body>` | Vérifier la structure HTML avant de copier vers les autres pages |
| Collision d'identifiants / cible `collapse` cassée | `data-bs-target` ne correspondait pas à l'`id` du conteneur menu | Aligner `data-bs-target="#monMenu"` et `id="monMenu"` | Contrôler la correspondance des `id` à chaque duplication |
| Attribut `aria-current="page"` sur un lien non actif | Copie-coller de la `navbar` sans mise à jour de l'état courant | Déplacer `active` et `aria-current="page"` sur le lien de la page active | Mettre à jour l'état actif sur chaque fichier HTML |
| Doublon de `value="VP-001"` dans `<select>` | Valeurs d'options non mises à jour lors de l'ajout des équipements | Renseigner une référence unique par `<option>` (`TV-001`, `BAF-001`, etc.) | Générer ou vérifier la liste des codes depuis `liste.html` |

---
---

## 5. Défi de niveau 3 (si réalisé)

- **Défi choisi** (A, B, C ou D) : A. Thème sombre
- **Démarche suivie** : ajout d'un bouton `#themeToggle` dans la `navbar`, d'un script JS modifiant l'attribut `data-bs-theme` (`light` / `dark`) sur `<html>` et mémorisant le choix via `localStorage`, puis test du basculement sur les 3 pages.
- **Résultat** (captures dans `journal/seance-01/captures/`) : mode sombre fonctionnel sur la navigation, le tableau, le formulaire et la carte détail, avec conservation du choix au changement de page.
- **Limites constatées** : il faut dupliquer le bloc `<script>` et le bouton sur chaque fichier HTML tant qu'il n'y a pas d'inclusions PHP ; un léger flash blanc peut apparaître au chargement initial si le script est en bas de `<body>`.

Pour le défi C (Tailwind), complétez la comparaison :

| Critère | Bootstrap | Tailwind |
|---|---|---|
| Nombre de classes sur la page liste | | |
| Lisibilité du HTML | | |
| Rapidité pour obtenir un premier résultat | | |
| Liberté de personnalisation | | |

---

## 6. Auto-évaluation finale (sans IA, de mémoire)

**1. Quatre balises sémantiques de structure et leur rôle**

> <header> pour l'en-tête et la navigation, <nav> pour les liens de déplacement, <main> pour le contenu principal, <footer> pour le pied de page.

**2. Pourquoi associer `label` et champ avec `for` et `id` ?**

> Pour lier  le libellé au champ(focus)

**3. Effet de `col-md-6` à 500 px, puis à 900 px**

> pour 500px ca occupe toute la largeur et pour 900 px ca occupe la moitie 

**4. Différence entre `container` et `container-fluid`**

> container est centre avec des marges sur les cotes ; container-fluid prend toute la largeur de l'ecran.

**5. Priorité entre `style.css` et Bootstrap pour une même propriété**

> c'est la derniere charge qui est prioritaire 

**6. Intérêt et coût d'un framework CSS**

> gain de temps car css predefini 

---

## 7. Bilan

- **Une notion maintenant claire** :
- **Une notion encore floue** :
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) :
- **Part du travail assistée par l'IA** (estimation en %) :
- **Question à poser en début de séance 2** :

### Niveau perçu après la séance

| Compétence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Structure d'une page HTML | ☐ | ☐ | ☐ | ☒  |
| Formulaire HTML | ☐ | ☐ | ☐ | ☒  |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☒  | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☐ | ☒  |
| Tests responsive | ☐ | ☐ | ☒  | ☐ |

---

## 8. Liste de contrôle avant rendu

- [x] Pages validées sans erreur
- [x] Numéro ETU renseigné en tête de journal
- [x] Journal placé dans `journal/seance-01/` du dépôt public
- [x] Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`
- [x] Sources placées dans `seance-01/`, commits poussés
- [x] Tag `seance-01` créé et poussé
