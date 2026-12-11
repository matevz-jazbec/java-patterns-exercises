# Labeled Pattern

## Assignment

Read the given program in [LabeledPattern.java](LabeledPattern.java) and work out what it prints.

1. Start with a small size such as `n = 3`. Trace the loops by hand and write down what each row prints.
2. Predict the output for `n = 7`. Run the program and compare the actual output with your prediction.
3. Explain why the first line is blank and how the program chooses between a star and a number.

## Example output

The example uses `n = 7`. The first line is blank.

```text

1
*2
3*3
*4*4
5*5*5
*6*6*6
```

## My solution

When the row and column numbers match, `continue rowLoop` ends the current row and starts the next one. This happens immediately in the first row, so it prints a blank line. Before reaching the diagonal, the program prints the row number if one index is odd and the other is even. Otherwise, it prints a star.

## Try it out

Open a terminal in the extracted project folder and run the following commands.

```
cd labeled-pattern
javac LabeledPattern.java
java LabeledPattern
```
