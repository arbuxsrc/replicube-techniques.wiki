## Operator precedence

Ref: https://www.lua.org/pil/3.5.html

Understanding operator precedence in the complex formula will help remove brackets.

Operator precedence is:
* ^
* not  - (unary)
* \*   /
* +   -
* ..
* <   >   <=  >=  ~=  ==
* and
* or

so the following:
```lua
return x == 0 or (y==3 and z>4)
```

is the same as the script below. This is because and runs with a higher precedence than or, but saves you 1 size for the bracket removal.

```lua
return x == 0 or y==3 and z>4
```