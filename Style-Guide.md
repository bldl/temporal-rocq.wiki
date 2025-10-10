## Tabs
* Size: 2.
* Spaces.
## Spacing
One blank line between two separate things.
This does not include comments for title of functions or function steps.
## Import and Scopes - Ordering
1. Imports from Stdlib.
2. Imports from Temporal - Sections should be ordered by number.
3. Open scopes - Z should be final scope.
## Comments
All functions referring to the Temporal Proposal should have a comment like this:
```
(* 1.1.1 SomeFunction *)
Definition SomeFunction ...
```
The function steps of mechanized functions should be commented like this (as far as possible):
```
(*>> 1. Let x be 2 <<*)
let x := 2 in
(*>> 2. Let y be 7 <<*)
let y := 2 in
(*>> 3. Return x + y <<*)
x + y.
```