# Labeled Pattern

## Assignment

Read the given program in [LabeledPattern.java](LabeledPattern.java) and predict what it prints for `n = 7`. Try tracing the first few rows by hand before running it. Explain why the first line is blank and how the program chooses between a star and a number.

## My solution

When the row and column numbers match, `continue rowLoop` ends the current row and starts the next one. This happens immediately in the first row, so it prints a blank line. Before reaching the diagonal, the program prints the row number if one index is odd and the other is even. Otherwise, it prints a star.

<details>
<summary>Show the expected output for n = 7</summary>

```text

1
*2
3*3
*4*4
5*5*5
*6*6*6
```

</details>

## Try it out

Open a terminal in the extracted project folder and run the following commands.

```bash
cd labeled-pattern
javac LabeledPattern.java
java LabeledPattern
```
