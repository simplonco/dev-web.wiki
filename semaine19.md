# Semaine 19

## Objectifs :
- JS "moderne" : ES6 / Babel
- React
- NodeJS/Express


## J1

[Rappel JS](https://developer.mozilla.org/fr/docs/Web/JavaScript/Une_réintroduction_à_JavaScript)

### JS moderne

#### Ecmascript ES6 / ES2015

+ [Babel](http://babeljs.io) : transforme votre code es2015 en code es5 ( javascript "normal" )
+ [Learn ES2015](http://babeljs.io/docs/learn-es2015/)
+ [Essayer ES2015](http://babeljs.io/repl/)
+ [Babel CLI](https://babeljs.io/docs/usage/cli/)

+ [ES6 Essentials](http://www.2ality.com/2015/08/getting-started-es6.html)

```javascript
sudo npm install babel-cli --save-dev
sudo npm install babel-preset-es2015 --save-dev
touch .babelrc
echo '{ "presets": ["es2015"] }' > .babelrc

./node_modules/.bin/babel panier.es6 --out-file panier.js

```
+ .babelrc : fichier de config de babel


ES6
- classes
- fonctions fléchées
- templates
- modules
- ...

» todos app

+ [Exploring ES6](http://exploringjs.com/es6/)
  + [classes](http://www.2ality.com/2015/02/es6-classes-final.html)
  + [modules](http://www.2ality.com/2014/09/es6-modules-final.html)
  + [tableaux](http://www.2ality.com/2014/05/es6-array-methods.html)


## Annexes

+[:tv: Workshops Le Wagon](https://www.youtube.com/playlist?list=PLkbmdtbypn7RqYSvBqewZNtf9uFEYs0KN)
  + [:tv: Web component design](https://www.youtube.com/watch?v=ewxMpl09OwE)

  + [:tv: Intro dataviz avec D3](https://www.youtube.com/watch?v=ZEtyr9C01cg)

  + [:tv: Bonnes pratiques de l'emailing marketing :fr:](https://www.youtube.com/watch?v=jEBDJQP8qyU)

+ [ :tv: Deepdive es6/es2015 :fr:](https://www.youtube.com/watch?v=uL9uAAzkFmI)

[:memo: Les promesses en JS](http://www.sitepoint.com/overview-javascript-promises/)
[:memo: Les promesses / Babel](http://babeljs.io/docs/learn-es2015/#promises)

+ [bases de NPM](http://maxlab.fr/2015/03/comprendre-et-maitriser-npm-introduction/)

+ [Express](http://expressjs.com)
+ [Firebase](https://www.firebase.com/docs/web/guide/understanding-data.html)

# [:book: UI Design & Dev](http://www.anotheruiguy.com/ux-design-dev/_book/)