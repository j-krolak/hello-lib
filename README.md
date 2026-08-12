# hello-lib

`@j-krolak/hello` to prosta biblioteka Node.js zawierająca pojedynczą funkcję `hello()`, która zwraca powitalny napis.

## Cel projektu

⚠️ Ta biblioteka powstała **wyłącznie w celach edukacyjnych** — do nauki i testowania takich rzeczy jak publikowanie pakietów npm, changesety (`@changesets/cli`), przepływy pracy w GitHub Actions czy integracja z Claude Code. Nie jest przeznaczona do użytku produkcyjnego.

## Instalacja

```bash
npm install @j-krolak/hello
```

## Użycie

```js
const hello = require("@j-krolak/hello");

console.log(hello()); // "Hello version 2"
```
