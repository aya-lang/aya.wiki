# Variables

Variables may only contain 12 or less lower case letters. They are assigned using the colon (:) operator. The value is left on the stack after the assignment has occurred.
1 :a      .# => 1
3:b a +   .# => 4

Variables may only be 12 characters long. If a variable is more than 12 characters long, the parser will print a warning and only use the first 12 characters of the variable. This means that two seemingly different variable names that share the same first 12 characters will be considered the same variable.
thisisaverylongvariablename
|---used---|--ignored-->

If the first 12 characters are the same, the rest is ignored. The parser evaluates them as the same variable:
aya> "hello":abcdefghijklmnop;
aya> abcdefghijklmnop
"hello"

.# The last 4 letters of this var are different
aya> abcdefghijklwxyz
"hello"
Special Character Variables
Any of the named special characters can be used as a variable. Since variables can only contain lowercase letters, the parser translates the special character into its name and uses the name as the variable internally. This means that internally, the character and the name of the character are the same variable. Unicode characters that do not have a defined name cannot be used as variables. Variables congaing special characters may only be one symbol long.
aya> 0.05:α;
aya> 100 α *
5.0

.# the number 1 is only assigned to β
aya> 1:βα
1 0.05

aya> αβ
0.05 1

Internally, character names are the same variable as the character.
aya> 2:alpha;
aya> 4:β;
aya> α beta *
8

# Variable Scope

