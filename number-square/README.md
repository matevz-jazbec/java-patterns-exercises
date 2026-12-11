# Number Square

## Assignment

Print an `n × n` square of numbers. Start numbering rows and columns at 1. At each position, print whichever number is smaller. Print nothing for zero or a negative size.

## My solution

[NumberSquare.java](NumberSquare.java) compares the row and column numbers as it goes through the grid. In row 3, for example, the first two positions are `1` and `2`. From the third column onward, the smaller value is the row number, so it continues with `3`.

### Example output

The example uses `n = 7`.

```text
1111111
1222222
1233333
1234444
1234555
1234566
1234567
```

## Try it out

Open a terminal in the extracted project folder and run the following commands.

```bash
cd number-square
javac NumberSquare.java
java NumberSquare
```
