# Window

## Assignment

Draw a window that is `3n` characters wide and `n + 2` rows high. Use stars for the outside border and a vertical bar down the center. Leave the other positions blank. The original task also asks for no output or a short message when `n` is zero or negative.

## My solution

[Window.java](Window.java) checks each position. It prints a star on the first or last row, on either side, or in the center column. For `n = 3`, the frame is nine characters wide and five rows high, and the bar is in the fifth column. The solution uses a positive size and does not explicitly handle zero or negative values.

### Example output

The example uses `n = 3`.

```text
*********
*   *   *
*   *   *
*   *   *
*********
```

## Try it out

Open a terminal in the extracted project folder and run the following commands.

```bash
cd window
javac Window.java
java Window
```
