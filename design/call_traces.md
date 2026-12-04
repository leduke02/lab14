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
