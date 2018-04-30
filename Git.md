# Git

## Initialisation du projet

- initialisation

```shell
git init
touch readme.md
atom readme.md
```

- premier commit

```shell
git add .

git commit -m "initialisation du projet"
```

-   création d'un repository distant sur github.com : <https://github.com/iStuffs/excerpt.git>
-   ajout du remote

```shell
git remote add origin https://github.com/iStuffs/excerpt.git
```

-   Ajout du fichier .gitignore : lien utile <https://www.gitignore.io>

```
touch .gitignore
atom .gitignore
```

-   push du projet sur github

```shell
git push origin master
```

## Récupération du projet

```bash
cd chemin/vers/votre/repertoire
git clone https://github.com/iStuffs/excerpt.git
```

## création d'une branche

Créer une branche et se placer dessus

```bash
git checkout -b ma-branche
```

équivalant de

```bash
git branch ma-branche
git checkout ma-branche
```