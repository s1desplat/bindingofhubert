# Binding of Hubert

Un atelier de découverte de la programmation web à travers une série d'exercices guidés. En aidant Hubert dans son aventure, les participants s'initient progressivement au HTML, au CSS et à quelques notions de formulaires. Les pages utilisent JavaScript pour vérifier les réponses, afficher des retours et débloquer la suite.

## Démarrer l'atelier

Ouvrez `exercices/html/index.html` dans un navigateur, puis suivez les pages dans l'ordre. Pour réaliser les exercices, modifiez les fichiers HTML et CSS correspondants dans un éditeur, puis rechargez la page dans le navigateur.

Aucune étape de compilation ou installation de dépendances n'est documentée dans le dépôt.

## Parcours

| Page | Notions abordées |
| --- | --- |
| Introduction | Présentation de l'atelier |
| Exercice 1 | Balises HTML : titres, liens et boutons |
| Exercice 2 | CSS : affichage `inline-block` et marges |
| Exercice 3 | Champs HTML et mise en forme CSS |
| QCM 1 | Révision des notions précédentes |
| Exercice 5 | Créer et centrer un carré rouge en HTML/CSS |
| Exercice 6 | Modifier une recette avec une liste, des cases à cocher et du style de texte |
| Exercice 7 | Construire et valider un formulaire |
| QCM 2 | Révision finale |
| Conclusion | Fin de l'aventure |

Les pages sont numérotées comme dans le dépôt : le premier QCM est la page `exercice_4.html` et le second `exercice_8.html`.

## Organisation

```text
exercices/
├── css/       # Feuilles de style des exercices
├── html/      # Pages de l'atelier, de l'introduction à la conclusion
├── img/       # Illustrations et ressources visuelles
├── js/        # Vérifications et retours interactifs
└── pedago/    # Guides destinés à l'équipe pédagogique (release/pedago)
```

## Ressources pédagogiques

La branche `release/pedago` contient des guides Markdown dans `exercices/pedago/` pour les exercices 1, 2, 3, 5, 6 et 7. Ils précisent le contexte, les objectifs, des exemples de résultats attendus et des conseils d'accompagnement.

La branche `release/student` contient le parcours destiné aux participants sans ces guides d'animation. Les deux branches partagent les pages de l'atelier ; leurs fichiers d'exercices diffèrent notamment dans les éléments de départ à compléter.
