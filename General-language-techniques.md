There are a number of techniques that help reduce size and/or speed for your solutions.

## Removing If Then End tokens

Not particularly great for speed, but Lua has a short cut

```lua
if x > 0 and y < 1 then return 2 else return 3 end -- tokens: 15, speed: 4.429
```

is equivalent to:

```lua
return x > 0 and y < 1 and 2 or 3 end -- tokens: 12, speed: 4.673
```

## Short Circuit evaluation

Lua has short circuit logic for and and or so will only evaluate the necessary parts of the equation. Changing the order of the x any y checks above keeps the same speed, but speeds up the evaluation:

```lua
if y < 1 and x > 0 then return 2 else return 3 end -- tokens: 15, speed: 4.571
```

To get best outcomes speed wise, without changing size:
* Use the most likely failure conditions first for any And operators
* Use the most likely passing conditions first for any Or operators 

