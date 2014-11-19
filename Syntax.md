# Syntax

## Calculator
`Regular` - 20 = 20 <br/>
`Hex` - 0x0123456789abcdef = 81,985,529,216,486,895 _case insensitive_<br/>
`Binary` - 0b0100101 = 37 <br/>
`Scientific` - 20e2 = 2,000 _case insensitive_<br/>
<br/>
You can use `()` or `[]` as parenthesis. Technically `{}` works as parenthesis if you don't have a semicolon in there.<br/>
There is also a setting to make the `^` operator be either xor or raised to a power.<br/>
`2^2` = 4 or `2**2` = 4<br/>
Or when doing xor<br/>
`2^1` = 3<br/>
`2**1` = 2 always.
<br/>
`~` does binary negation also.<br/>

### Ternary Operator
For those of you from C++ land, you know about the ternary operator. `a ? b : c` is the syntax. [Wikipedia link](http://en.wikipedia.org/wiki/?:).
```c
if (a)
  return b
else
  return c
```

## Commas
You can use commas wherever you want, they just get dropped.<br/>
`20,10381401` = 20,103,813,01 = 2,010,381,301 <br/>
`0x10424984` = 0x1042,4984<br/>

Similarly C++11 syntax works.<br/>
For example `1'200'301` == `1,200,301`


## Implicit Parentheses
Sometimes parentheses are generated for you.<br/>
Say you're halfway through typing and you wanna multiply something by a big number at the end.<br/>
`13 + 12 * 17 ** 2` = 3,481<br/>
Just add a parenthesis at the end!<br/>
`13 + 12 * 17 ** 2) 12` = 3,481 * 12 = 41,772<br/>
The calculator will automatically put any stray parenthesis at the very beginning of the line.

## Implicit Multiplication
You can use implicit multiplication to avoid typing. <br/>
`2sin(3)` = 0.1 -> 2 * sin (3) <br/>
This works on variables too (assuming the number comes first).<br/>
`4c` = 1,199,169,832<br/>
`c4` = NaN though because c4 can be a variable.<br/>
`c 4` = 1,199,169,832 because the space lets the calculator know it's not a single token.<br/>

## Vectors
`{1;1;2}` = you know what this equals.<br/>
`{1;1;{2;3}}` is a vector you can use. Good luck mathing it though. <br/>
`{1;1;{2;3}} + {4;7;{9;23}}` = {5; 8; {11; 26}} works though if you're into that kind of thing.<br/>
`dot{{1;2;1};{2;4;2}}` = 12 is how you do a dot product (because it takes multiple parameters.<br/>
`cross{{1;2;1};{2;4;2}}` = {0; 0; 0} works also.<br/>
`normalize {2;4;2}` = {0.41; 0.82; 0.41} to normalize vectors.<br/>
`length {2;4;2}` = 4.9 is a real thing too.<br/>
`sin {2;4;2}` = {0.03; 0.07; 0.03} you can use any operator on vectors and they'll try their best to operate.