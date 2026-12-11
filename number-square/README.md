# Number Square

## Assignment

Implement `numberSquare(int n)` to print an `n × n` square of numbers.

- Number the rows and columns from 1. At each position, print the smaller of its row number and column number.
- For zero or a negative size, print nothing or show a short message.

## Example output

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

## My solution

[NumberSquare.java](NumberSquare.java) compares the row and column numbers as it goes through the grid. In row 3, for example, the first two positions are `1` and `2`. From the third column onward, the smaller value is the row number, so it continues with `3`.

## Try it out

Open a terminal in the extracted project folder and run the following commands.

```
cd number-square
javac NumberSquare.java
java NumberSquare
```
