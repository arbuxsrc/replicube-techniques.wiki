## Color indexes
* Colors <=0 represent a blank voxel
* Colours 1-16 are also represented by colour constants
* Colours 17 and up are repeats of Colours 1-16

<img width="1762" height="112" alt="CleanShot 2025-07-18 at 22 14 49@2x" src="https://github.com/user-attachments/assets/cc9172fe-91c1-49f1-a2a8-27d88802b4e7" />

The basic colour constants are listed (binary first):
* 00000 : 0x00 : blank
* 00001 : 0x10 : WHITE
* 00010 : 0x02 : GREY
* 00011 : 0x03 : BLACK
* 00100: 0x04 : PEACH
* 00101 : 0x05 : PINK
* 00110 : 0x06 : PURPLE
* 00111 : 0x07 : RED
* 01000:  0x08 : ORANGE
* 01001 : 0x09 : YELLOW
* 01010 : 0x0a : LIGHT GREEN
* 01011 : 0x0b : GREEN
* 01100: 0x0c : DARK BLUE
* 01101 : 0x0d : BLUE
* 01110 : 0x0e : LIGHT BLUE
* 01111 : 0x0f: BROWN
* 10000: 0x10 : DARK BROWN


## Returning errors will leave the voxel blank.
The following will return results with +inf/-inf (dividing by 0).
```lua
return x/x
```
<img width="714" height="732" alt="CleanShot 2025-07-18 at 21 13 43@2x" src="https://github.com/user-attachments/assets/57edb566-43a2-40f4-bdd5-526de32a63df" />

Beware: Wrapping a +inf/-inf in a sign() function will return 1 for +inf and -1 for -inf so will change the shape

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

## Diagonally parallel Bars
<img width="676" height="674" alt="CleanShot 2025-07-18 at 21 02 29@2x" src="https://github.com/user-attachments/assets/d62728f3-b5f3-4cd9-8d3b-0976d4a44538" />

```lua
return sign(x*y)
```

Use the following to change the sides of the bars:
```lua
return sign(x*-y)
```

## Diagonally parallel 3-cubes
<img width="708" height="732" alt="CleanShot 2025-07-18 at 21 09 13@2x" src="https://github.com/user-attachments/assets/7be9134a-d08e-4e57-a9f5-bd981cbe4471" />
```lua
return sign(sqrt(x*y*z*z))
```

## Corner bricks
<img width="748" height="706" alt="CleanShot 2025-07-18 at 21 04 22@2x" src="https://github.com/user-attachments/assets/7e631707-4811-4761-b067-72090da7a0f9" />

```lua
return sign(x*y*z)
```

## 3 voxel side block

<img width="720" height="682" alt="CleanShot 2025-07-18 at 21 08 00@2x" src="https://github.com/user-attachments/assets/72ce6048-f5c4-4488-b18a-d45c4781e3f8" />

```lua
return sqrt(x)
```

## Opposing arrows

<img width="718" height="642" alt="CleanShot 2025-07-18 at 21 18 36@2x" src="https://github.com/user-attachments/assets/dde09930-61b9-49e5-a4e9-ab74c8b9a99d" />

```lua
return x/y/z
```



