# Call traces

Newest call on top. Answers flow back down the pile.

## contains(&[7, 12, 3], 3): target found at the end

```
+------------------------------------------------+
| contains([3], 3)                               |
| first item 3 == target 3, so stop              |
| returns true                                   |
+------------------------------------------------+
| contains([12, 3], 3)                           |
| first item 12 != 3, so ask about the rest      |
| gets true back, returns true                   |
+------------------------------------------------+
| contains([7, 12, 3], 3)                        |
| first item 7 != 3, so ask about the rest       |
| gets true back, returns true                   |
+------------------------------------------------+
```

Answer flows back: true, then true, then true. 3 calls.

## contains(&[7, 12, 3], 5): target missing

```
+------------------------------------------------+
| contains([], 5)                                |
| base case: an empty list contains nothing      |
| returns false                                  |
+------------------------------------------------+
| contains([3], 5)                               |
| first item 3 != 5, so ask about the rest       |
| gets false back, returns false                 |
+------------------------------------------------+
| contains([12, 3], 5)                           |
| first item 12 != 5, so ask about the rest      |
| gets false back, returns false                 |
+------------------------------------------------+
| contains([7, 12, 3], 5)                        |
| first item 7 != 5, so ask about the rest       |
| gets false back, returns false                 |
+------------------------------------------------+
```

Answer flows back: false, then false, then false, then false. 4 calls.

## all_distinct(&[4, 9, 4]): a repeat

```
+---------------------------------------------------------+
| all_distinct([4, 9, 4])                                 |
| 3 items, so not the base case                           |
| asks contains([9, 4], 4): contains makes 2 calls        |
|   ([9, 4], then [4]) and returns true                   |
| 4 appears in the rest, so returns false                 |
+---------------------------------------------------------+
```

1 call to all_distinct (it never recurses), 2 calls to contains.

## all_distinct(&[1, 2, 3]): no repeat

```
+---------------------------------------------------------+
| all_distinct([3])                                       |
| base case: one item has no repeats                      |
| returns true                                            |
+---------------------------------------------------------+
| all_distinct([2, 3])                                    |
| asks contains([3], 2): 2 calls, returns false           |
| 2 is not in the rest, so calls all_distinct([3])        |
| gets true back, returns true                            |
+---------------------------------------------------------+
| all_distinct([1, 2, 3])                                 |
| asks contains([2, 3], 1): 3 calls, returns false        |
| 1 is not in the rest, so calls all_distinct([2, 3])     |
| gets true back, returns true                            |
+---------------------------------------------------------+
```

Answer flows back: true, then true, then true.
3 calls to all_distinct and 5 calls to contains (3 + 2; the base case asks nothing).
