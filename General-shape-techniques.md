## Steps - positive x down to negative x
<img width="738" height="682" alt="CleanShot 2025-07-18 at 21 01 36@2x" src="https://github.com/user-attachments/assets/386978ee-0bd7-41f7-a7c5-df7b229990a6" />


```lua
return x==y
```

## Steps - negative x down to positive y
<img width="766" height="706" alt="CleanShot 2025-07-18 at 21 01 14@2x" src="https://github.com/user-attachments/assets/139d0221-3288-49d9-b523-4d9c8ec900a0" />

```lua
return ~x==y-1
```

## Filled steps

<img width="598" height="640" alt="CleanShot 2025-07-18 at 21 00 31@2x" src="https://github.com/user-attachments/assets/d8cad1b8-9b89-4d4f-b871-484f81e59448" />

```lua
return sign(x-y)
```

## Diagonal Bars
<img width="676" height="674" alt="CleanShot 2025-07-18 at 21 02 29@2x" src="https://github.com/user-attachments/assets/d62728f3-b5f3-4cd9-8d3b-0976d4a44538" />

```lua
return sign(x*y)
```

Use the following to change the sides of the bars:
```lua
return sign(x*-y)
```

## Corner bricks
<img width="748" height="706" alt="CleanShot 2025-07-18 at 21 04 22@2x" src="https://github.com/user-attachments/assets/7e631707-4811-4761-b067-72090da7a0f9" />

```lua
return sign(x*y*z)
```
