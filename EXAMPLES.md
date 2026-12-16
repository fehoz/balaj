# balaj examples

Worked examples for balaj: each one shows a small input with a unused scan problem and the exact report it produces.

## Example 1

```
$ balaj sample1.txt
balaj: variable 1: ok (unused scan)
```

Exit status: 0.

## Example 2

```
$ balaj sample2.txt
balaj: variable 2: ok (unused scan)
```

Exit status: 0.

## Example 3

```
$ balaj sample3.txt
balaj: variable 3: warn (unused scan)
```

Exit status: 1.

