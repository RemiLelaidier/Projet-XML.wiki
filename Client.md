## Introduction

- Le projet tourne sous Polymer v2, la documentation est disponible [ici](https://www.polymer-project.org/2.0/docs/devguide/feature-overview)
- Polymer est un framework orienté composants, vous pouvez coder vos propres composants ou les trouver un téléchargement libre [ici](https://www.webcomponents.org/)

## Installation

Tout d'abord :

- On installe [NPM](https://www.npmjs.com/get-npm)
- On installe le cli :

```
npm install -g polymer-cli
```

- On installe Bower pour les dépendances :
```
npm install -g bower
```

Ensuite on se place dans le dossier cli du projet

- On télécharge les dépendances (aka les composants) :
```
bower install
```

- Et on sert le client avec le CLI :
```
polymer serve
```

## Ajouter un composant depuis webcomponents.org :

Tout d'abord, on l'ajoute dans le bower.json, dans la section dependancies
```
"dependencies": {
    ...
    "nomDuComposant": "lien fourni dans webcomponents"
    ...
  }
```

Ensuite on l'installe
```
bower install
```