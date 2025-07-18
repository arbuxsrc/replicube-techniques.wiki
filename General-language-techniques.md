There are a number of techniques that help reduce size and/or speed for your solutions.

## Removing If Then End tokens

Not particularly great for speed, but Lua has a short cut

```lua
if x > 0 and y < 1 then return 2 else return 3 end -- tokens: 15, speed: 4.429
```

is equivalent to:

```lua
return x > 0 and y < 1 and 2 or 3 -- tokens: 12, speed: 4.673
```

## Short Circuit evaluation

Lua has short circuit logic for and and or so will only evaluate the necessary parts of the equation. Changing the order of the x any y checks above keeps the same speed, but speeds up the evaluation:

```lua
if y < 1 and x > 0 then return 2 else return 3 end -- tokens: 15, speed: 4.571
```

To get best outcomes speed wise, without changing size:
* Use the most likely failure conditions first for any And operators
* Use the most likely passing conditions first for any Or operators 

## Working with infinities

With copious amounts of 0-value coordinates, get to know how lua deals within infinite values

* Wrapping a +inf/-inf in a sign() function will return 1 for +inf and -1 for -inf so will change the shape from blanks (where the infinities are calculated) to values again (1,-1)

## Get the LUA version

While not exposed, standard Lua functionality, including a default import of the math library, is available in the interface.

For example, the following script prints out the Lua version in the debug window

```lua
if x==0 and y==0 and z==0 then print (_VERSION) end
```
<img width="1366" height="202" alt="CleanShot 2025-07-18 at 21 31 20@2x" src="https://github.com/user-attachments/assets/fe1e306b-9a70-4f7f-8271-ac56a9540df8" />

