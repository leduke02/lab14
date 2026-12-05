# Notes

## Reflection (five sentences)
The table was easier to change than the match, because fixing or adding a room is one row of data instead of edits in several places.
 It was harder at first because room numbers start at 1 while array positions start at 0, so I had to convert once in exits.
 A bug in the table would show up in play as a one-way tunnel, a room with the wrong neighbor, or a crash on room 20 if the conversion were wrong.
 Because the cave is data, tests like cave_is_symmetric can check the whole table at once, which I could not do with separate match arms.
 The recursive contains hands the rest of the list to a new call and stops at the empty list, while a loop would stay in one call and change an index each time around.

TODO: what was easier or harder with the table than with the original `match`, and what a bug in the
table would look like in play. Add one sentence on how the recursive `contains` differs from
a loop that does the same job.
