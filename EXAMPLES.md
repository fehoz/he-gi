# towit examples

Worked examples for towit: each one shows a small input with a pem guard problem and the exact report it produces.

## Example 1

```
$ towit sample1.txt
towit: certificate 1: warn (pem guard)
```

Exit status: 1.

## Example 2

```
$ towit sample2.txt
towit: certificate 2: warn (pem guard)
```

Exit status: 1.

## Example 3

```
$ towit sample3.txt
towit: certificate 3: fix (pem guard)
```

Exit status: 1.

