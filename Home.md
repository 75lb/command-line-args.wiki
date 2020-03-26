## Documentation

Get started by looking at the API documentation. There are two things you need to learn - the `commandLineArgs` function (exported by this module) and the `OptionDefinition` object it accepts as input.

* API reference
  * [`commandLineArgs(optionDefinitions, [options])`](https://github.com/75lb/command-line-args/blob/master/doc/API.md)
  * [`OptionDefinition`](https://github.com/75lb/command-line-args/blob/master/doc/option-definition.md)
* [Notation rules](https://github.com/75lb/command-line-args/wiki/Notation-rules)
* [Validation](https://github.com/75lb/command-line-args/wiki/Validation)
* [Usage guide generator](https://github.com/75lb/command-line-usage)
* [How to use with native ECMAScript modules](https://github.com/75lb/command-line-args/wiki/How-to-use-with-native-ECMAScript-modules)
* [How to use with rollup](https://github.com/75lb/command-line-args/wiki/How-to-use-with-rollup)

To try out command-line-args, follow the instructions in [Typical usage](https://github.com/75lb/command-line-args/wiki/Typical-usage-example).

### Parse options

More detail and examples regarding the options you can pass to [`commandLineArgs`](https://github.com/75lb/command-line-args/blob/master/doc/API.md).

* [`partial`](https://github.com/75lb/command-line-args/wiki/Partial-parsing)
* [`stopAtFirstUnknown`](https://github.com/75lb/command-line-args/wiki/stopAtFirstUnknown)
  * [Terminate parsing at the `--` arg](https://github.com/75lb/command-line-args/wiki/Terminate-parsing-with-a-double-hypen)
  * [Implement command parsing (git-style)](https://github.com/75lb/command-line-args/wiki/Implement-command-parsing-(git-style)).
  * [Implement multiple command parsing (docker-style)](https://github.com/75lb/command-line-args/wiki/Implement-multiple-command-parsing-(docker-style)).
* [`camelCase`](https://github.com/75lb/command-line-args/wiki/camelCase)

### Option definition features

Examples of various option definition features.

* Multiples
  * [`multiple`](https://github.com/75lb/command-line-args/wiki/Greedy-multiples)
  * [`lazyMultiple`](https://github.com/75lb/command-line-args/wiki/Lazy-multiples)
  * [Avoiding ambiguity](https://github.com/75lb/command-line-args/wiki/Ambiguity-with-multiples)
* [`type`: using custom option types](https://github.com/75lb/command-line-args/wiki/Custom-type-example)

### Other usage examples

Miscellaneous other examples.

* [Typical usage](https://github.com/75lb/command-line-args/wiki/Typical-usage-example)
* [Usage in a mocha test script](https://github.com/75lb/command-line-args/wiki/Mocha-test-script-example)
* [How to implement a negating flag (--no-something)](https://github.com/75lb/command-line-args/wiki/How-to-implement-a-negating-flag-(--no-something))
