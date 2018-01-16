A common pattern with command line applications is to use `--` to terminate parsing, leaving all remaining arguments to be treated as unknown values even if they begin with a hyphen.

## Example

Say you want to collect two things - an application name and a list of arguments to run it with. 

### Method 1
```js
const commandLineArgs = require('command-line-args')
const optionDefinitions = [
  { name: 'app' },
  { name: 'args', multiple: true }
]

const options = commandLineArgs(optionDefinitions, { stopAtFirstUnknown: false })
console.log(options)
```

Now, we would like to run this script passing in `git` to `--app` and `merge --squash -m My commit message` to `--args`...

```
$ node example.js --app git --args merge --squash -m My commit message
```

This script will crash, throwing an `UNKNOWN_OPTION: Unknown option: --squash` exception. This is due to ambiguity - some of the values (`--squash` and `-m`) passed to `--args` look like options themselves.

