# Reference Guide

## Numbers and strings

numbers : `1`,`2` etc; `0.5`, `1.3333` etc

they push their value to stack

strings are constructed like: `s"Hello"`,`s"The World"` etc

thet push the value inside the quotes to stack

## Arithmetic and boolean operators

They are : `+`, `-`, `*`, `/`, `%`, `=`, `>`, `<`, `and`, `or`, `not`

`not` does : a -> (not a)

The others do : a b -> (a `operator` b)

`.` does : a -> nothing , then print(a)

`dup` does : a -> a a

`over` does : a b -> a b a (duplicates second 2nd top value)

`swap` does : a b -> b a

`drop` does : a -> nothing

`cat` does : a b -> (a..b) -> concat two strings

`d` and `m` : prints the data in stack and mem respectively, non-destructive (`dump` & `mem` pushes it to stack as a string)

## Comments:

Comments are written inside `(` and `)`. They won't grt evaluated.

for example: `(this is a comment)`

## Loops

for loop is like: `(end) (start) do (body) ;`

for example: `10 1 do i ;`

here, `i` is a special word that pushes the current number in a loop.

begin..until is the repeat until loop: `begin (body,  (condition) ) until`

for example: `1 begin 1 + dup 5 = until`

it pushes 1, starts loop, adds 1 to the top of stack, duplicate it, check whether its 5, end loop if it is.

to break it, use `br`

## conditionals

`if` (and `else` -> optional) is like: `(condition) if (if_body) else (else_body) ;`

`if` checks whether the top valuebof stack is `true`

for example: `1 1 = if s"Yes" else s"No" ;`

the `1 1 =` checks whether 1 is equal to 1, which true. The `if` block runs and pushes "Yes" to the stack.`else` block won't run

## Define words (functions)

defining a word (space between `:` & name and body & `;` required): `: (name) (body) ;`

for example: `: square dup * ;`

This defines a word named `square` which duplicates top of stacl and multiplies

now we can use it like this: `5 square (pushes 25 to stack)`

## Memory table

`!` to store a value at a key : `(value) (key) !`

for example : `10 3 !`

this stores the value 10 at address/key 3 

`@` to fetch data at a key : `(key) @`

for example : `3 @`

this will push 10 in our case

`nxt` to increment the value at key 1 by 1 and push new value (use as a pointer of some sort)

for example : `5 nxt !`

Initially, value of key 1 is 1. `nxt` changed it to 2. Now we are storing value 5 at key 2

we can change value of key 1 to anything and make `nxt` increment from there

for example : `50 1 ! (store 50 at key 1) 100 nxt !`

we changed value of key 1 to 50. now, we are storing value 100 at key 51

