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

```
bower install --save <nom du composant>
```

## Tester avec l'api en local

Vous devez installer cette extension pour chrome [ici](https://chrome.google.com/webstore/category/extensions?utm_source=chrome-app-launcher-info-dialog)

Sinon vous vous retrouverez avec une belle erreur CORS.

