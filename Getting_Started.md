# Getting Started

## Installation

In order to try kfl, we need to set it up

Before that, make sure you have **Lua5.2 or above** on your system (meaning, Luajit won't work).

If you have [prefixell](https://github.com/TBApknoob12MC/prefixell.git) installed, just do:
```bash
prefixell pkg add gh:TBApknoob12MC/kindafl -g
```

Or, just clone the repo and change dir to that folder:
```bash
git clone https://github.com/TBApknoob12MC/kindafl.git
cd kindafl
```

## Using the REPL

The interactive repl will be our starting point. We can start it with:

```bash
lua5.2 kindafl.lua r
```

change the `lua` command according to your version.

## Quickstart

Now type : `m"std"`

Similar to the `#include` directive in C, this includes the standard library which is necessary for conpiling.

Now try this:

```
1 2 +
```

You can see: `stack: 3`

Here, we first pushed 1, and then 2, into the stack.
Then we popped and then added the top two numbers on the stack together and push tge result back.

that is: a b -> (a + b)

## The stack

The stack is the heart of kindafl. Most operations involve stack manipulation.

It's a structure where we push data, and then pop the last pushed data.

The data that gets in last goes out first and the one that went first comes last.

## Hello, World!

Ah yes, the classic starting point on programmers.

A hello world will look like this:

```
s"Hello, World!" .
```

Here, we pushed the string "Hello, World!" to the stack and then the dot (".") popped it and printed the data.

