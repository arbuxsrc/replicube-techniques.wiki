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


