
```js
const options = commandLineArgs(optionDefinitions)
```

```
$ example --input one.js two.js
```

```js
const options = commandLineArgs(optionDefinitions, { strict: true })
```

```
$ example --input one.js two.js
```
