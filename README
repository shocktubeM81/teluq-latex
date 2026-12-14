# Modèle LaTeX — TÉLUQ

Modèle LaTeX personnel pour préparer des travaux, des examens et des
documents de révision à la TÉLUQ.

Le projet fournit une base réutilisable avec une page titre, une mise
en page en français et des styles pour présenter du code source.

Ce modèle n’est pas un modèle officiel de la TÉLUQ. Les consignes de
chaque cours et de chaque évaluation demeurent prioritaires.

## Fonctionnalités

- Page titre personnalisable.
- Mise en page au format lettre avec marges de 1 pouce.
- Interligne de 1,5 et pagination.
- Table des matières facultative.
- Présentation de code Java, Python, MATLAB, JSON et MongoDB.
- Possibilité d’exclure les numéros de lignes de la copie du code.
- Intégration de fichiers sources au PDF avec un lien pour les ouvrir.
- Outils pour les équations, les unités, les tableaux et les figures.
- Bibliographie gérée avec `biblatex` et Biber.

Les fonctions de copie et d’ouverture des fichiers joints dépendent
du lecteur PDF. Leur fonctionnement a été vérifié avec Adobe Acrobat.

## Prérequis

Pour compiler le document :

- une distribution LaTeX, comme TeX Live ou MiKTeX;
- le moteur **pdfLaTeX**;
- `latexmk` pour automatiser la compilation;
- Biber pour la bibliographie.

Les packages utilisés sont déclarés dans les fichiers du dossier
`styles/`. Ils doivent être installés dans la distribution LaTeX.

Pour travailler dans Visual Studio Code, l’extension
[LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)
est recommandée.

## Structure du projet

| Fichier ou dossier | Rôle |
|---|---|
| `main.tex` | Document principal et renseignements à personnaliser |
| `styles/teluq.sty` | Mise en page et outils généraux |
| `styles/teluqcode.sty` | Présentation du code et intégration des fichiers sources |
| `.vscode/` | Configuration partagée pour Visual Studio Code |
| `.gitignore` | Exclusion des fichiers générés |
| `LICENSE` | Licence MIT |

Le fichier principal ne contient aucune réponse ni section imposée.
Le contenu peut être rédigé directement dans `main.tex` ou réparti
dans plusieurs fichiers avec `\input`.

## Démarrage

1. Télécharger le dépôt ou le cloner :

   ```bash
   git clone https://github.com/shocktubeM81/teluq-latex.git
   ```

2. Créer une copie de travail pour le cours ou l’évaluation.

3. Modifier les métadonnées dans `main.tex` :

   - sigle et titre du cours;
   - titre et sous-titre du document;
   - nom de l’étudiant;
   - code permanent;
   - nom du professeur;
   - date de remise.

4. Ajouter le contenu à l’endroit indiqué.

5. Compiler le document.

Les renseignements présents dans le modèle sont fictifs.

## Compilation

Depuis la racine du projet :

```bash
latexmk -pdf -outdir=build main.tex
```

Le PDF obtenu se trouve dans `build/main.pdf`.

Dans Visual Studio Code, la recette **Compilation complète** utilise
les réglages de `.vscode/settings.json`. Cette configuration place
actuellement le PDF à côté de `main.tex` et les fichiers auxiliaires
dans `build/`.

Les PDF et le dossier `build/` sont ignorés par Git.

## Organiser le contenu

Pour ajouter une question directement dans le document :

```latex
\section{Question 1}

Rédiger la réponse ici.
```

Pour séparer le contenu en plusieurs fichiers :

```latex
\input{sections/question1.tex}
```

Les dossiers et fichiers de contenu sont à créer selon les besoins.

Pour afficher la table des matières, décommenter ces lignes
dans `main.tex` :

```latex
\tableofcontents
\clearpage
```

## Présenter du code

### Code écrit directement dans le document

```latex
\begin{lstlisting}[style=javastyle]
public class Exemple {
    public static void main(String[] args) {
        System.out.println("Bonjour !");
    }
}
\end{lstlisting}
```

### Code provenant d’un fichier

Créer le fichier source, puis utiliser son chemin relatif :

```latex
\lstinputlisting[
    style=javastyle,
    caption={Classe \texttt{Exemple}},
    label={lst:Exemple},
]{src/Exemple.java}
```

Les autres styles disponibles sont :

- `pythonstyle`;
- `matlabstyle`;
- `jsonstyle`;
- `mongodbstyle`;
- `databasestyle`.

### Fichier source joint au PDF

Pour intégrer le fichier au PDF et afficher un lien centré :

```latex
\boutoncode{src/Exemple.java}
```

Le lien affiche « Ouvrir Exemple.java ».

Le fichier est intégré lors de la compilation. Il n’est donc pas
nécessaire de fournir le dossier source avec le PDF pour accéder
à cette pièce jointe.

### Garder un extrait et son lien ensemble

Pour un extrait assez court pour tenir sur une page :

```latex
\par\noindent
\begin{minipage}{\linewidth}
    \lstinputlisting[
        style=javastyle,
        caption={Classe \texttt{Exemple}},
    ]{src/Exemple.java}

    \boutoncode{src/Exemple.java}
\end{minipage}
\par
```

## Bibliographie

Le style prévoit un fichier bibliographique nommé `biblio.bib`
à la racine du projet.

Pour citer une référence :

```latex
\autocite{cleReference}
```

Pour afficher la bibliographie, décommenter :

```latex
\printbibliography
```

## Contributions

Les corrections et suggestions sont les bienvenues.

Les modifications sont préparées dans la branche `dev`, puis intégrées
à `main` lorsque leur fonctionnement a été vérifié.

Avant de proposer une modification, compiler le document et vérifier
la présentation du PDF.

## Licence

Ce modèle est distribué sous [licence MIT](LICENSE).

## Projet connexe

Un modèle plus élaboré pour les rapports en génie à l’UQAT est
également disponible :
[uqat-genie-latex](https://github.com/shocktubeM81/uqat-genie-latex).
