# zoqud examples

Worked examples for zoqud: each one shows a small input with a dotenv lint problem and the exact report it produces.

## Example 1

```
$ zoqud sample1.txt
zoqud: variable 1: fix (dotenv lint)
```

Exit status: 1.

## Example 2

```
$ zoqud sample2.txt
zoqud: variable 2: ok (dotenv lint)
```

Exit status: 0.

## Example 3

```
$ zoqud sample3.txt
zoqud: variable 3: ok (dotenv lint)
```

Exit status: 0.

