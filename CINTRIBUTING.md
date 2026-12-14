# Contribuer à teluq-latex

Les corrections et suggestions d’amélioration sont les bienvenues.

## Objectif

Fournir un modèle LaTeX simple et réutilisable pour les travaux
et examens à la TÉLUQ.

Le modèle doit rester facile à comprendre, à adapter et à compiler.
Il ne constitue pas un modèle officiel de la TÉLUQ : les consignes
de chaque cours demeurent prioritaires.

## Proposer une modification

1. Créer une branche à partir de `dev`.
2. Effectuer les modifications.
3. Compiler `main.tex` et vérifier le PDF obtenu.
4. Ouvrir une pull request vers `dev`, en expliquant les changements.

La branche `main` contient la version stable du modèle.
Les modifications y sont intégrées depuis `dev` lorsqu’elles sont prêtes.

## Points à vérifier

- Conserver une mise en page cohérente.
- Utiliser des chemins relatifs.
- Éviter les dépendances supplémentaires sans besoin clair.
- Employer des renseignements fictifs dans les exemples.
- Ne pas inclure de fichiers temporaires, de PDF générés
  ou de contenu du dossier `build/`.
- Documenter les nouvelles commandes et options utiles.

## Signaler un problème

Ouvrir une issue en précisant le problème, le résultat attendu
et, si possible, un exemple minimal permettant de le reproduire.

Pour un problème de compilation, préciser le moteur LaTeX utilisé
et joindre le message d’erreur pertinent.

## Licence

Les contributions sont proposées sous la même
[licence MIT](LICENSE) que le projet.
