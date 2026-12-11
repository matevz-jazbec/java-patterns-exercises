# Sandglass

## Assignment

Write a method that draws an hourglass of stars in an `n × n` grid. Start with a full row, make each row narrower toward the middle, and widen the rows again toward the bottom. Use spaces outside the hourglass. An odd size has one narrowest row. An even size has two. Print nothing for zero or a negative size.

## My solution

[Sandglass.java](Sandglass.java) takes `n` as the size. It looks at each position in the grid and uses the two diagonals to decide where the stars belong. Between the diagonals, the rows lose two stars at a time toward the middle and gain them again afterward.

### Example output

The example uses `n = 7`.

```text
*******
 *****
  ***
   *
  ***
 *****
*******
```

## Try it out

Open a terminal in the extracted project folder and run the following commands.

```bash
cd sandglass
javac Sandglass.java
java Sandglass
```
