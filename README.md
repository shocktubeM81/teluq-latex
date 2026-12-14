# Modèle LaTeX — TÉLUQ

Modèle LaTeX personnel pour préparer mes travaux et examens à la TÉLUQ.

Développé au fil de mes cours, ce modèle fournit une base simple et
réutilisable pour présenter des réponses, des explications et du code
source dans un document cohérent.

## Fonctionnalités

- Page titre avec les renseignements du cours et de l’étudiant.
- Table des matières et organisation par questions.
- Mise en page et intitulés en français.
- Présentation de code source avec coloration syntaxique.
- Numéros de lignes exclus de la copie dans les lecteurs PDF compatibles.
- Possibilité d’intégrer les fichiers sources au PDF avec un lien pour les ouvrir.

Certaines fonctions du PDF, notamment l’ouverture des fichiers joints,
dépendent du lecteur utilisé. Adobe Acrobat Reader est recommandé
pour consulter ces pièces jointes.

## Utilisation

1. Télécharger le dépôt ou le cloner.
2. Créer une copie du modèle pour le travail ou l’examen.
3. Adapter les renseignements de la page titre.
4. Remplacer le contenu d’exemple par les réponses.
5. Compiler le fichier principal avec les outils LaTeX de son choix.

Pour insérer un fichier Java :

```latex
\lstinputlisting[
    style=javastyle,
    caption={Classe \texttt{Cercle}},
    label={lst:Cercle},
]{src/modifs/Cercle.java}
```

Pour intégrer ce fichier au PDF et afficher un lien permettant de l’ouvrir :

```latex
\boutoncode{src/modifs/Cercle.java}
```

Le fichier joint correspond à la version présente au moment de la compilation.

## Portée du modèle

Ce projet est un modèle personnel et non un modèle officiel de la TÉLUQ.
Il doit être adapté aux consignes de chaque cours et de chaque évaluation.

Pour un examen, son utilisation doit respecter les outils et les documents
autorisés par la personne responsable du cours.

## Évolution

Le modèle évoluera selon mes besoins et les cours suivis.
Les corrections et suggestions d’amélioration sont les bienvenues.

```latex
\lstinputlisting[
    style=javastyle,
    caption={Classe Cercle},
]{src/modifs/Cercle.java}
```
## Projet connexe

Je maintiens également un modèle plus élaboré pour mes rapports
en génie à l’UQAT :
[uqat-genie-latex](https://github.com/shocktubeM81/uqat-genie-latex).
