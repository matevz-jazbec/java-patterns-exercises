# Chessboard

## Assignment

Draw an `n × n` chessboard for a positive `n`. Represent each square with a `2 × 2` block of characters. Use stars for filled squares and spaces for empty squares. Alternate filled and empty squares across each row and down each column.

## My solution

[Chessboard1.java](Chessboard1.java) fills a square when its row and column are both odd or both even. [Chessboard2.java](Chessboard2.java) fills it when the sum of the row and column is even. The two checks identify the same squares. Both programs print each board row twice to give the squares their height.

### Example output

Both solutions produce this output for `n = 4`.

```text
**  **
**  **
  **  **
  **  **
**  **
**  **
  **  **
  **  **
```

## Try it out

Open a terminal in the extracted project folder and run the following commands.

```bash
cd chessboard
javac Chessboard1.java Chessboard2.java
java Chessboard1
java Chessboard2
```
