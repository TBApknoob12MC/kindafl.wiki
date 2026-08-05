# Reference Guide

## Numbers and strings

numbers: `1`,`2` etc; `0.5`, `1.3333` etc

they push their value to stack

strings are constructed like: `s"Hello"`,`s"The World"` etc

thet push the value inside the quotes to stack

## Arithmetic and boolean operators

They are: `+`, `-`, `*`, `/`, `%`, `=`, `>`, `<`, `and`, `or`, `not`

`not` does: a -> (not a)

The others do: a b -> (a `operator` b)

Tip: Because kfl uses a "Virtual Stack" (vstack) during compilation, code like `1 2 +` doesn't actually exist at runtime! The compiler is smart enough to just put `3` in your Lua code.

`.` does: a -> nothing , then print(a)

`dup` does: a -> a a

`over` does: a b -> a b a (duplicates second 2nd top value)

`swap` does: a b -> b a

`drop` does: a -> nothing

`cat` does: a b -> (a..b) -> concat two strings

`rgsc`(INTERNAL: ignore for most of the time): reset compiler's internal local variable counter back to 1

`d` and `m`: prints the data in stack and mem respectively, non-destructive (`dump` & `mem` pushes it to stack as a string)

## Comments:

Comments are written inside `(` and `)`. They won't get evaluated.

for example: `(this is a comment)`

## Loops

for loop is like: `(end) (start) do (body) ;`

for example: `10 1 do i ;`

here, `i` is a special word that pushes the current number in a loop.

begin..until is the repeat until loop: `begin (body, condition) until`

for example: `1 begin 1 + dup 5 = until`

it pushes 1, starts loop, adds 1 to the top of stack, duplicate it, check whether its 5, end loop if it is.

to break it, use `br`

## Conditionals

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

`!` to store a value at a key: `(value) (key) !`

for example: `10 3 !`

this stores the value 10 at address/key 3 

`@` to fetch data at a key: `(key) @`

for example: `3 @`

this will push 10 in our case

if you don't want to set memory addresses manually, you can use variables: `::var (name) ||` (you will soon know why it looks so bad)

now store a val or get its val just like before: `(val) (name) !` and `(name) @`

## I/O

we can write data to files with `write`: `(data) (filename) write`

`read` to read from a file and push its contents: `(filename) read`

to obtain user input and push it to stack, use `numin` if it's a number or `strin` if it's a string

## Including other files

to include another kfl file: `m"(name)"`

for example: `m"std"`

to include a lua file: `l"(name)"`

for example: `l"std"`

with this, if you define a function in the lua file, you can run them just by typing its name - enabling interop with lua

for example:

```lua
--file.lua
function hello_world()
  stack[#stack+1] = "Hello, world!" --push to stack
end
```

```
m"std" (load standard library)
l"file" (load our file)
hello_world (this will push hello world to stack)
```

## Quotations (anonymous words/functions)

they are blocks of code pushed to stack that can be executed later with `exec`

we can make one with: `[ (body) ]`

for example: `[ 1 2 + ]`

to execute them, use `exec`

because of these, we have certain combinators - words that work on quotations

`bi` does: val quot1 quot2 -> quot1(val) quot2(val)

like this: `5 [ 2 * ] [ 3 + ] bi` -> 10 8

`cond` is an `if` that uses quotations: `(condition) (quotation that runs if true) (quotation that runs if false) cond`

for example: `5 5 = [ s"true" . ] [ s"this won't run" . ] cond`

`times` takes a quotation and run it `n` times: `(number) (quotation) times`

for example: `5 [ 2 3 ] times`

this executes `[ 2 3 ]` 5 times

`curry` makes a new quotation by taking a value on stack and appending a quotation: `(value) (quotation) curry`

for example: `10 [ 2 * ] curry`

makes a new quotation: `[ 10 [ 2 * ] exec ]`

this quotation pushes 10 and a quotation and immediately executes that

`comb` is similar. here, it appends a quotation to another: `(quotation) (quotation) comb`

for example: `[ 1 2 3 ] [ + + ] comb`

makes a new quotation: `[ [ 1 2 3 ] exec [ + + ] exec ]`

this pushes first quotation and immediately runs it followed by the second

## Scoped blocks

these are used to reduce stack juggling (repeated use of `over`, `swap`, `dup` etc)

they are like: `<{ (vars) ? (body) }>`

for example (assume stack is : 5 6): `<{ x y ?  y x - }>`

here x becomes 5 and y becomes 6 then we push y then x and subtract x from y (y - x -> 6 - 5) 

one thing is that, the variable order with respect to top of stack iss right to left

that is, in `1 2 3 <{ a b c ? (body) }>` c is top of stack (3), b is the one below c (2), and a is below b (1) -> `a:1,b:2,c:3`

## Metaprogramming (macros)

macros are like words, but they get replaced by their content at compile time. Also, they can take arguments

a macro can be defined like (no space between `x:` and name ): `x:(name) (body) ;`

arg-less example: `x:macro 1 2 + ;`

we can now use it as `macro` and it will get replaced by `1 2 +` which gets compiled

for macro with arguments, we can position them like `#1`, `#2`, `#3` etc: `x:macro_with_args #1 #2 + ;`

to call macros with args: `::(name) (arg1) | (arg2) | (arg3) ||`

in our example: `::macro_with_args 3 | 4 ||`

here, `#1` and `#2` gets replaced with 3 and 4 and gets added (3 4 +)

we have c-style `#ifdef` too: `x? (macro_name) (compiled if macro exists) el (compiled if macro doesn't exist) fi`

for example(assume macro `mac_name` exists): `x? mac_name 1 2 + el s"This part won't get compiled" fi`

`r:` is a powerful yet dangerous feature that runs a lua code at compile time and then compiles what it returns (it has access to the compiler's env as `self` too so you can even modify the compiler)

for example: `r: return "1 2 +" ;`

here, the lua code returns `1 2 +` which itself gets compiled

## Requiring lua files and making them stack compatible

if you don't want to bundle lua files into final compiled lua file using `l""`, you can use `use` which is basically `require()` with extra steps:
```
s"luafile" s"lf" use
```

this basically imports a lua module named `luafile.lua` as `lf`

but these functions havr no guarantee to gaf about the stack.

So, in order to actually use stuff, we will need to have a definition (kinda like ffi but for standard lua functions):
```
d:lf.funcname a3 ;
```

here, we define that the function `lf.funcname` takes in 3 arguments from stack (arg1 -> topmost element,arg2 -> below it, and so on).

This function will push its return values to stack (if only one return, then: top of stack; if more than one, then: return 1 -> deep in stack, final return value -> topmost)

we can even use it to make imterfaces for lua built-in functions like `math.min`, `os.execute`, `print` etc.

Lets do a `print` example:
```
d:print a1 ;
s"Hello, world!" print
```