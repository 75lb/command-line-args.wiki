### Scenario

You have a `Boolean` flag defined, e.g. `--dev`.

```
$ example --dev
```

You add `dev: true` to your config file making it the default state. Now, you no longer need to set `--dev` every time. 

```
$ example
```

However, occasionally you might want to temporarity unset `dev` mode at the command line. You need a negating flag. 

```
$ example --no-dev
```

Command-line-args does not have a built-in opinion on how a negating flag should be defined (to enable users to name options in their own language). Here is an example implementation.

### Example

```js
const commandLineArgs = require('command-line-args')
const optionDefinitions = [
  { name: 'dev', type: Boolean, defaultValue: true },
  { name: 'no-dev', type: Boolean }
]

const options = commandLineArgs(optionDefinitions)
const dev = options.dev && !options['no-dev']
console.log(`dev: ${dev}`)
```

### Usage

```
$ node example.js
dev: true

$ node example.js --dev
dev: true

$ node example.js --dev --no-dev
dev: false

$ node example.js --no-dev
dev: false
```
