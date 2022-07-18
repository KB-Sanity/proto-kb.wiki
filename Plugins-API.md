## LayoutEditorAPI

### getKeyboard(): [KeyboardAPI](#keyboardapi) - return current keyboard api

## KeyboardAPI

### addKeyCap(params?: object): string - add new keycap to keyboard with provided parameters
params:
- position?: object - position of new keycap, default - append keycap next to last keycap
  - x: number - x axis position in keyboard units
  - y: number - y axis position in keyboard units
- size?: object - size of new keycap
  - width: number - width of keycap in keyboard units, default - 1
  - height: number - height of keycap in keyboard units, default - 1
- pivot?: object - pivot point for keycap rotation in absolute coords
  - x: number - x axis pivot position in keyboard units, default - 0
  - y: number - y axis pivot position in keyboard units, defualt - 0
- angle?: number - keycap rotation angle in degrees, default - 0
- legends?: object - legends that will displayed on keycap
  - topLeft, top, topRight, left, center, right, bottomLeft, bottom, bottomRight, frontLeft, front, frontRight - legend data for each position
    - text: string - text of legend, required
    - color?: string - legend color in HEX format, default - #000000
    - size?: number - size of legend (currently not working)
- color?: string - keycap color in HEX format, default - #CCCCCC

return - new keycap id

### moveBy (position?: object) - relative move keycap
position:
- x: number - x move distance
- y: number - y move distance