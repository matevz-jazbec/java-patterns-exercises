# Sandglass

## Assignment

Implement `drawSandglass(int n)` to draw an hourglass of stars in an `n × n` grid.

- Start with a full row, narrow the rows toward the middle, and widen them again toward the bottom. Use spaces outside the hourglass.
- An odd size has one narrowest row. An even size has two.
- For zero or a negative size, print nothing.

## Example output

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

## My solution

[Sandglass.java](Sandglass.java) takes `n` as the size. It looks at each position in the grid and uses the two diagonals to decide where the stars belong. Between the diagonals, the rows lose two stars at a time toward the middle and gain them again afterward.

## Try it out

Open a terminal in the extracted project folder and run the following commands.

```
cd sandglass
javac Sandglass.java
java Sandglass
```
