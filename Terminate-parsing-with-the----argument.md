A common pattern with command line applications is to use `--` to terminate parsing, leaving all remaining arguments to be treated as unknown values even if they begin with a hyphen.

## Example

Say you want to collect two things - an application name and a list of arguments to run it with. We expect passing a list of program arguments (e.g. `-m My message` etc) to be problematic as some of the values passed may resemble options themselves causing ambiguity issues.

### Method 1: use `--option=value` notation
```js
const commandLineArgs = require('command-line-args')
const optionDefinitions = [
  { name: 'app' },
  { name: 'args', multiple: true }
]

const options = commandLineArgs(optionDefinitions)
console.log(options)
```

Now, we would like to run this script passing in `git` to `--app` and `merge --squash -m My commit message` to `--args`...

```
$ node example.js --app git --args merge --squash -m My commit message
```

This script will crash, throwing an `UNKNOWN_OPTION: Unknown option: --squash` exception. This is due to ambiguity - some of the values (`--squash` and `-m`) passed to `--args` look like options themselves.

We can address the ambiguity by using `--option=value` notation but it's probably too much to expect the user to append `--args=` to each value resembling an option.

```
$ node example.js --app git --args merge --args=--squash --args=-m My commit message
{ app: 'git',
  args: [ 'merge', '--squash', '-m', 'My', 'commit', 'message' ] }
```

### Method 2: use `partial: true`

Another method is to use partial parsing, defining only the `--app` option and leaving everything else to be returned in `_unknown`.

```js
const commandLineArgs = require('command-line-args')
const optionDefinitions = [
  { name: 'app' }
]

const options = commandLineArgs(optionDefinitions, { partial: true })
console.log(options)
```

Here's a usage example.

```
$ node example.js --app git merge --squash -m My commit message
{ _unknown: [ 'merge', '--squash', '-m', 'My', 'commit', 'message' ],
  app: 'git' }
```

This gives us the output we need but ambiguity problems will arise if we later add an `-m` option to our list of option definitions.

### Method 3: use `stopAtFirstUnknown`

