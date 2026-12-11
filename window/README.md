# Window

## Assignment

Implement `drawWindow(int n)` to draw a window `3n` characters wide and `n + 2` rows high.

- Fill the top and bottom rows with stars.
- In each interior row, put a star in the first, last, and center columns. Use spaces everywhere else.
- For zero or a negative size, print no visible characters.

## Example output

The example uses `n = 3`.

```text
*********
*   *   *
*   *   *
*   *   *
*********
```

## My solution

[Window.java](Window.java) checks each position. It prints a star on the first or last row, on either side, or in the center column. For `n = 3`, the frame is nine characters wide and five rows high, and the bar is in the fifth column. For zero or a negative size, the method prints no visible characters. With `n = 0` or `n = -1`, it can still print blank lines.

## Try it out

Open a terminal in the extracted project folder and run the following commands.

```
cd window
javac Window.java
java Window
```
