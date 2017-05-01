Welcome to the aya-lang wiki!

Check  the sidebar for the pages in the wiki.

## A Tour of Aya

==Overview==

Aya is a stack based programming language originally intended for code golf and programming puzzles. Unlike other stack-based programming languages, it supports user-defined types, macro-like function definitions, key-value pair dictionaries, and natural variable scoping rules allowing for more complex programs and data structures.

Aya comes with a rapidly-growing standard library written entirely in Aya code. The standard library features types such as matrices, stacks, dates and more. It also features hundreds of functions for working working on numerical computations, strings, plotting and file I/O. It even features a basic turtle library for creating drawings in the plot window.

Aya also features a minimal GUI that interfaces with Aya's stdin and stdout. The GUI features, plotting, tab-completion for special characters, and an interactive way to search QuickSearch help data.

===Basic language features===

Aya is a stack based language. The code

 1 1 +

will return "2".

All lowercase letters are used for variables. The colon (<code>:</code>) operator is used for assignment.

 .# This is a line comment
 "Hello" :first
 "World!" :snd

Almost everything else is an operator. The <code>:P</code> operator will print the item on the top of the stack to stdout.

 first " " + snd + :P

Blocks are used to define functions.

 {2*}:double
 4 double .# will return 8

Blocks may have arguments and local variables. In the example below, <code>a</code>, <code>b</code>, and <code>c</code> are arguments and <code>x</code>, <code>y</code>, and <code>z</code> are local variables.

 {a b c : x y z, 
  [a b c] .# a list with a, b and c inside
 }:myfun;

the following will call "myfun" and assign 1 to <code>a</code>, 2 to <code>b</code>, and 3 to <code>c</code> within the scope of the function. It will return the list [1 2 3].

 1 2 3 myfun

Aya also supports dictionaries. <code>{,}</code> creates an empty dictionary. The operator <code>.:</code> is used for dictionary assignment.

 {,} :dict
 3 dict.:x
 dict.x .# returns 3

Variables may also be assigned within the dictionary literal

 {, "hi":a  4:b }:dict
 dict.a .# returns "hi"
 dict.b .# returns 4

Additional features are outlined in the [https://github.com/nick-paul/aya-lang/wiki wiki]

==Standard library==

The Aya standard library consists of type definitions, mathematical functions, string and list operations, plotting tools and even a small turtle graphics library. It also defines functions and objects for working with colors, dates, files, GUI elements, and basic data structures such as queues, stacks, and sets. The standard library also contains a file which defines extended ASCII operators for use when code golfing.

The complete standard library can be explored [https://github.com/nick-paul/aya-lang/tree/master/base here].