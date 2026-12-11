# Java Pattern Printing Exercises

Five university exercises on nested loops and console output in Java. Each folder includes the source code and an example of the pattern it prints.

| Example output | How the pattern works | Source |
| --- | --- | --- |
| [Sandglass](sandglass/README.md) | Rows of stars narrow to the middle and widen again. | [Sandglass.java](sandglass/Sandglass.java) |
| [Window](window/README.md) | Stars form a rectangular frame with a vertical bar down the middle. | [Window.java](window/Window.java) |
| [Number square](number-square/README.md) | Each cell shows the smaller of its row and column numbers. | [NumberSquare.java](number-square/NumberSquare.java) |
| [Labeled pattern](labeled-pattern/README.md) | A labeled `continue` skips to the next row at the main diagonal. | [LabeledPattern.java](labeled-pattern/LabeledPattern.java) |
| [Chessboard](chessboard/README.md) | Two solutions draw the same board using different checks for alternating squares. | [Chessboard1.java](chessboard/Chessboard1.java) · [Chessboard2.java](chessboard/Chessboard2.java) |

## Getting started

You’ll need the [Java Development Kit (JDK)](https://adoptium.net/temurin/releases/), version 17 or later.

1. [Download ZIP](https://github.com/matevz-jazbec/java-patterns-exercises/archive/refs/heads/main.zip) and extract it.
2. Open a terminal in the folder containing `sandglass` and `chessboard`. In VS Code, choose **File → Open Folder**, select that folder, then choose **Terminal → New Terminal**.

## Run a pattern

To print an hourglass made of stars, run:

```bash
java sandglass/Sandglass.java
```

For another pattern, click its name in the **Example output** column above. Run the command shown there in the same terminal.

Each example sets the pattern size in `main`.
