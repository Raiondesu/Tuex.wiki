## Direct Download / CDN

https://unpkg.com/tuex

[Unpkg.com](https://unpkg.com) provides NPM-based CDN links. The above link will always point to the latest Tuex release on NPM.

You can also use a specific version/tag via URLs like https://unpkg.com/tuex@0.3.0

## NPM

```bash
npm install tuex --save
```
Or

```bash
npm i -S tuex
```

## Yarn

```bash
yarn add tuex
```

***

You must explicitly install Tuex via Vue.use() before utilizing it:

```js
Vue.use(Tuex);
```

## ECMAScript versions & TypeScript

If using ES5 or commonjs, Tuex should be imported as follows:
```js
var Tuex = require('Tuex');
// OR
var Tuex = require('Tuex/cjs');
```

ES6+/ES2015+ accepts both default import and precise one:
```js
import Tuex from 'tuex';
// OR
import Tuex from 'tuex/esm';
```

TypeScript supports types only with default imports:
```js
import Tuex from 'tuex';
```