Install command-line-args.

```
$ npm install command-line-args
```

## Create bundle without rollup plugins 

Example script (save it as `index.mjs`). This example loads the command-line-args [ECM distribution](https://github.com/75lb/command-line-args/blob/master/dist/index.mjs).

```js
import commandLineArgs from './node_modules/command-line-args/dist/index.mjs'

const optionDefinitions = [
  { name: 'verbose', type: Boolean }
]
const options = commandLineArgs(optionDefinitions)
console.log(options)
```

Example rollup config creating an ESM bundle (save as `rollup.config.js`).

```js
export default {
  input: 'index.mjs',
  output: {
    file: 'dist.mjs',
    format: 'esm'
  }
}
```

Run rollup to create the bundle.

```
$ rollup -c rollup.config.js
```

Run the bundle.

```
$ node dist.mjs --verbose
{ verbose: true }
```

## Create bundle using rollup plugins 

You can also load command-line-args as a CommonJS module this way:

```js
import commandLineArgs from 'command-line-args'
```

Rollup config required to achieve this.

```js
import resolve from 'rollup-plugin-node-resolve'
import commonjs from 'rollup-plugin-commonjs'

export default {
  input: 'index.mjs',
  output: {
    file: 'dist.mjs',
    format: 'esm'
  },
  plugins: [
    resolve(),
    commonjs()
  ]
}
```
