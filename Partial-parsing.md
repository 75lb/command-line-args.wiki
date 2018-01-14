By default, `commandLineArgs` will throw an exception if the user set an unexpected option or value. This is typically what we need, although there are times when need to be permissive - particularly when collecting args intended for a different application. For this, we have partial parsing.

To enable partial parsing, set `partial: true` in the method options:

```js
const optionDefinitions = [
  { name: 'value', type: Number }
]
const options = commandLineArgs(optionDefinitions, { partial: true })
```

Now, should any unknown args be passed at the command line:

```
$ example --milk --value 2 --bread cheese
```

They will be returned in the `_unknown` property of the `commandLineArgs` output with no exceptions thrown:

```js
{
  value: 2,
  _unknown: [ '--milk', '--bread', 'cheese']
}
```

Demonstrates how unknown options are handled with `partial` mode set to `true`. Without `partial` mode the following code would thrown `UNKNOWN_OPTION`.

```js
const commandLineArgs = require('command-line-args')

const optionDefinitions = [
  { name: 'depth', type: Number },
  { name: 'files', alias: 'f', type: String, multiple: true, defaultOption: true }
]

const options = commandLineArgs(optionDefinitions, { partial: true })

console.log(options)
```

Example output.

```
$ node example/unknown.js --depth 3 package.json README.md --unknown1 --unknown2
{ depth: 3,
  files: [ 'package.json', 'README.md' ],
  _unknown: [ '--unknown1', '--unknown2' ] }
```

