Imagine you'd like to use our example app to search for the query `-f`.

```
$ example --search -f
```

We have an ambiguity issue here: command-line-args will assume we are setting two options (`--search` and `-f`). In actuality, we are passing one option (`--search`) and one value (`-f`). In cases like this, avoid ambiguity by using `--option=value` notation:

```
$ example --search=-f
```
