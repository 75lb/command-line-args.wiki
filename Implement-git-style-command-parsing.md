```js
const commandLineArgs = require('../')

/* example <command> [options] target <command> [options] */
/* $ docker run [OPTIONS] IMAGE[:TAG|@DIGEST] [COMMAND] [ARG...] */

let argv = [ 'run', '-d', 'centos', 'bash', '-c', 'yum', 'install', '-y', 'httpd' ]

/* first parse */

let optionDefinitions = [
  { name: 'command', type: String, defaultOption: true }
]
let options = commandLineArgs(optionDefinitions, { argv, stopAtFirstUnknown: true })
argv = options._unknown

console.error(require('util').inspect(options, { depth: 6, colors: true }))
console.error('========')

/* second parse */
optionDefinitions = [
  { name: 'detached', alias: 'd', type: Boolean },
  { name: 'target', type: String, defaultOption: true }
]
options = commandLineArgs(optionDefinitions, { argv, stopAtFirstUnknown: true })
argv = options._unknown

console.error(require('util').inspect(options, { depth: 6, colors: true }))
console.error('========')

/* third parse */

optionDefinitions = [
  { name: 'target-command', type: String, defaultOption: true }
]
options = commandLineArgs(optionDefinitions, { argv, stopAtFirstUnknown: true })

console.error(require('util').inspect(options, { depth: 6, colors: true }))
```