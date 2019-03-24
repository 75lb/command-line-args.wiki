Install command-line-args.

```
$ npm install command-line-args
```

Load the ESM module directly (no rollup plugins required).

```js
import commandLineArgs from './node_modules/command-line-args/dist/index.mjs'
```

Using [rollup-plugin-node-resolve](https://github.com/rollup/rollup-plugin-node-resolve) with [rollup-plugin-commonjs](https://github.com/rollup/rollup-plugin-commonjs) (see [here](https://github.com/rollup/rollup-plugin-node-resolve#using-with-rollup-plugin-commonjs) for an example), you can load the module like this.

```js
import commandLineArgs from 'command-line-args'
```
