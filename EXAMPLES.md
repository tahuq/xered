# xered examples

Worked examples for xered: each one shows a small input with a invoice lint problem and the exact report it produces.

## Example 1

```
$ xered sample1.txt
xered: amount 1: warn (invoice lint)
```

Exit status: 1.

## Example 2

```
$ xered sample2.txt
xered: amount 2: warn (invoice lint)
```

Exit status: 1.

## Example 3

```
$ xered sample3.txt
xered: amount 3: fix (invoice lint)
```

Exit status: 1.

