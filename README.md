# Ondea Budget Plus — Cahier des charges

**Concevoir et développer, en HTML, CSS et JavaScript natifs, une application de budget personnel accessible, sécurisée et 100 % locale.**

Partie front-end du titre professionnel **Développeur web et web mobile (DWWM)** · RNCP 37674 · Bloc BC01
Centre de formation MODE 83 · Draguignan

🔗 **Version en ligne :** [lugo795.github.io/cahier-des-charges-budget-plus](https://lugo795.github.io/cahier-des-charges-budget-plus/)

![Tableau de bord attendu d'Ondea Budget Plus, thème sombre, sur ordinateur](img/d-tableau-de-bord.webp)

*Écran de référence : le tableau de bord attendu (thème sombre, ordinateur).*

---

## Bienvenue dans votre premier projet !

Ce cahier des charges est votre feuille de route pour toute la partie front-end. Vous allez construire **Ondea Budget Plus**, une application réelle, utilisée au quotidien pour tenir un budget personnel.

Le document décrit exactement ce qui est attendu : les écrans, les règles de gestion, les calculs, les contraintes techniques, l'accessibilité, la sécurité, les livrables et la façon dont votre travail sera évalué.

| | |
|---|---|
| **Un vrai besoin** | Une application utile au quotidien, pour un public débutant. |
| **Le référentiel** | Les 4 compétences du bloc front-end du titre DWWM. |
| **Très précis** | Chaque écran, chaque règle de calcul, chaque critère de finalisation. |
| **Évaluable** | Livrables, jalons et grille d'évaluation fournis. |

---

## Sommaire

1. Présentation du projet
2. Le lien avec le titre DWWM
3. Le public et les parcours
4. Les contraintes techniques
5. L'architecture des fichiers
6. Le modèle de données
7. La charte graphique
8. L'accessibilité
9. La sécurité côté navigateur
10. Les exigences fonctionnelles
11. Les règles de calcul
12. Le jeu de tests de recette
13. Les livrables
14. Le planning et les jalons
15. La grille d'évaluation
16. Annexes

---

## Les captures de l'application

### Thème sombre et thème clair

| Page « Catégories » — thème sombre | Tableau de bord — thème clair, texte agrandi |
|:---:|:---:|
| ![Page Catégories d'Ondea Budget Plus en thème sombre](img/d-categories.webp) | ![Tableau de bord d'Ondea Budget Plus en thème clair avec texte agrandi](img/clair.webp) |

### Version téléphone (390 px)

Le menu se replie derrière le bouton à trois traits.

| Tableau de bord | Ajouter une opération |
|:---:|:---:|
| <img src="img/m-tableau-de-bord.webp" alt="Tableau de bord d'Ondea Budget Plus sur téléphone" width="300"> | <img src="img/m-ajouter.webp" alt="Écran d'ajout d'une opération d'Ondea Budget Plus sur téléphone" width="300"> |

### Référence du test T-3

![Panneau du découvert avec un budget de 2 500 € et un découvert de 400 €](img/dash2.webp)

*Le panneau du découvert avec un budget de 2 500 € et un découvert de 400 €.*

---

## La page web

La version web reprend tout le contenu du cahier des charges, avec la même présentation et les captures de l'application.

**Lisibilité et confort**
- **Clair et sombre :** la page suit le réglage de l'appareil, et un bouton soleil / lune permet de changer de thème.
- **Taille du texte :** les boutons A− et A+ vont de 90 % à 135 % et affichent la taille en cours.
- **Contraste élevé :** un bouton dédié, pour les personnes malvoyantes.
- Le thème, la taille et le contraste choisis restent mémorisés au retour sur la page.

**Navigation**
- Sur ordinateur, le sommaire reste visible à gauche et met en avant le chapitre en cours ; une barre dorée en haut indique la progression de lecture.
- Sous 1 100 px, le sommaire s'ouvre en tiroir avec le bouton à trois traits (la touche Échap le referme).
- Bouton de retour en haut, lien d'accès direct au contenu pour le clavier, bouton « Copier » sur les blocs de code.

**Petits écrans**
- Aucun défilement horizontal, de 280 à 1 440 px de large.
- Sur téléphone, chaque tableau s'affiche en fiches, avec le nom de la colonne au-dessus de chaque valeur.

---

## Contenu du dossier

```
2-cahier-des-charges/
├── index.html      la page du cahier des charges
├── fonts.css       polices embarquées (aucune connexion nécessaire)
├── README.md       ce fichier
└── img/            captures de l'application
    ├── d-tableau-de-bord.webp
    ├── d-categories.webp
    ├── clair.webp
    ├── m-tableau-de-bord.webp
    ├── m-ajouter.webp
    └── dash2.webp
```

## Publier sur GitHub Pages

1. Créez le dépôt **`cahier-des-charges-budget-plus`** sur le compte `lugo795`.
2. Envoyez le contenu de ce dossier à la racine du dépôt (avec le dossier `img/`).
3. Dans **Settings → Pages**, choisissez **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
4. Après une ou deux minutes, la page est en ligne à l'adresse : https://lugo795.github.io/cahier-des-charges-budget-plus/

> Le nom du dépôt doit être exactement `cahier-des-charges-budget-plus` : c'est l'adresse indiquée dans la page (lien canonique et image de partage sur les réseaux sociaux).

---

© Ondea Web Studio · Jean-Claude Lugo — Centre de formation MODE 83, Draguignan
