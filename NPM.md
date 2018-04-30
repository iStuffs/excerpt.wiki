# NPM

## Initialisation 

```bash
npm init -y
```

option -y pour yes to all

## Light-server
```bash
npm i -D light-server
```

i: raccourcis pour install
-D: raccourcis pour --save-dev

Il est possible de lancer des scripts de ligne de commande depuis npm, il suffit de les définir dans la clé `scripts` du fichier package.json

```JSON
"script":
    "mon-script": "echo 'Coucou hibou'"
```

il suffit ensuite de lancer la commande suivante:

```bash
npm run mon-script
```

Quelques scripts standards ne nécessitent pas la commande `run` comme start et test...

-   ajout dans package.json du script start

```json
"scripts": {
  "start": "light-server -s . -w 'index.html, js/*.js, css/*.css'"
},
```

-   lancement du serveur

```
npm start
```