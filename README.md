# cny2027 (TBA)

## HTML/CSS setup
- Left
  - Header and Instructions
  - END Button
  - BEGIN Button
- Middle
  - Matrix:
- Right
  - Score Display
  - Time Display
  - Tray Display
  - Trick Display

## Variables
- `timer`: `undefined`
  - becomes a positive value once `startTimer()` is run.
  - is falsy again once `stopTimer()` is run.
- `seconds`: 100
  - decremented every second game is active.
  - game stops once this value reaches 0.
  - if game is won before it reaches 0, `score` is incremented by 10 for every second remaining.
- `score`: 0
  - incremented whenever a trio is eliminated.
- `matrix`: []
  - a 3 dimensional array. 
  - 3 x 3 x 6. 
  - Each value in the 3rd dimension is an integer (0 to 5), or an empty string.
- `tray`: []
  - An array of 6 integers.
- `tricks`: []
  - Each value represents a type.
  - "rm": Reshuffle Matrix. Every available tile currently in the matrix gets replaced with another tile.
  - "ct": Clear Tray. All cards in tray are sent back to the matrix.
  - "et": Extra Time: 50 seconds is added to `seconds`.
- `trios`: 18
  - Each trio is a matching set of 3 tiles. There are 54 (3 x 3 x 6) tiles, divided into 18 trios.
  - This number is decremented with every trio eliminated.
  - Once this number reaches 0, the game is won.

## Functions
- `reset(startTimer)`:
  - set all variables to default values.
  - for `matrix`, populate the array with randomly-generated trios.
  - if `startTimer` is `true`, run `startTimer()`.
- `placeTileInTray(row, col)`:
  - if `tray` already has 6 elements, exit early.
  - `row` and `col` reference the first two dimensions of `matrix`.
  - run `getMaxLevel()`.
  - Use the returned value, with `row` and `col`, to get the value within `matrix`.
  - Replace that value with an emoty string in `matrix`, then push that value into `tray`.
- `getMaxLevel(row, col)`:
  - `row` and `col` reference the first two dimensions of `matrix`.
  - from there, traverse the third dimension from the last element to first.
  - when encountering a value that is not an empty string, return the index.
  - if all elements are empty strings, return -1.
- `eliminateTriosInTray()`:
- `startTimer()`:
- `stopTimer()`:
- `decrementSeconds()`:
- `useTrick()`:
- `reshuffleMatrix()`:
- `clearTray()`:
- `returntoMatrix()`:
- `extraTime()`:
