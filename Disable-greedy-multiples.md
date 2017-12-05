```
$ example --files one.js two.js three.js
```

```js
const options = commandLineArgs(optionDefinitions, { greedy: false })
```

```
$ example --files one.js --files two.js --files three.js
```
