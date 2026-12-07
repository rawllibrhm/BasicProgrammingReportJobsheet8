# JOBSHEET 8 - LOOPS 2

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Loops_2-blue)
![Jobsheet](https://img.shields.io/badge/Jobsheet-8-success)
![Class](https://img.shields.io/badge/Class-TI__1I-purple)

## Student Identity

- **Name:** Raul Ibrahim Hernov
- **NIM:** 264107020258
- **Study Program:** D-IV Informatics Engineering
- **Class:** TI_1I

---

## 1. OBJECTIVE

In this practicum, I learn:

1. The concept of nested loops in algorithms.
2. The flow of nested loops.
3. The syntax of nested loops.
4. How to use nested loops to solve simple case studies.

> [!NOTE]
> All outputs in this report come from real runs of my programs.

---

## 2. LABS & ACTIVITIES

### 2.1 Experiment 1: Review of Loops 1

In this experiment, I review the FOR loop before learning nested loops. The program prints the character `*` n times side by side. The value of n is entered by the user.

#### 2.1.1 Program Code Java

```java
package jobsheet8;
import java.util.Scanner;

public class Star25 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter the value of n = ");
        int n = sc.nextInt();

        for (int i = 1; i <= n; i++) {
            System.out.print("*");
        }
        System.out.println();
        sc.close();
    }
}
```

I use `print`, not `println`, inside the loop. So the stars stay on the same line. The `System.out.println();` after the loop only moves the cursor to a new line.

#### 2.1.2 Execution Result / Screenshot Output

Test with n = 5:

```
Enter the value of n = 5
*****
```

I also run the program with n = 3 and n = 7:

```
Enter the value of n = 3
***
```

```
Enter the value of n = 7
*******
```

| n | Number of `*` printed |
|---|---|
| 3 | 3 |
| 5 | 5 |
| 7 | 7 |

The number of stars is always the same as n, because the loop runs n times and prints one star in each loop.

#### 2.1.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **If the initialization i = 1 is changed to i = 0 without changing the condition, how many * characters are printed when n = 5? Explain.**

$\color{#1a7f37}{\textbf{Answer:}}$ The program prints **6 stars**. With `i = 0` and the condition `i <= n`, the value of `i` is 0, 1, 2, 3, 4, and 5. That is 6 values, so the loop runs 6 times. Before, `i` started from 1, so there were only 5 loops.

```
Enter the value of n = 5
******
```

$\color{#0969da}{\textbf{Question 2:}}$ **If the condition i <= n is changed to i < n, how many times does the loop run when n = 5? Why is the result different?**

$\color{#1a7f37}{\textbf{Answer:}}$ The loop runs **4 times** (`i` = 1, 2, 3, and 4). The result is different because `i < n` does not include the last value. When `i` is 5, the condition `5 < 5` is false, so the loop stops before it prints the fifth star.

```
Enter the value of n = 5
****
```

$\color{#0969da}{\textbf{Question 3:}}$ **Predict the output of the following code fragment when n = 9, then verify it by replacing the FOR loop in your program and running it. Modify this code so that it prints the odd positive numbers that do not exceed n.**

```java
for (int i = 2; i <= n; i += 2) {
    System.out.print(i + " ");
}
```

$\color{#1a7f37}{\textbf{Answer:}}$ My prediction: the loop starts from 2 and adds 2 every time, so `i` is 2, 4, 6, and 8. The next value is 10, which is more than 9, so the loop stops. The output is `2 4 6 8`. I ran the code to check it:

```
Enter the value of n = 9
2 4 6 8 
```

The prediction is correct. To print the odd positive numbers, I change the start value to 1:

```java
for (int i = 1; i <= n; i += 2) {
    System.out.print(i + " ");
}
```

```
Enter the value of n = 9
1 3 5 7 9 
```

I also test n = 8. The program prints `1 3 5 7`, so it does not print a number more than n.

$\color{#0969da}{\textbf{Question 4:}}$ **Explain why changing the increment i++ to i-- (with the condition still i <= n) makes the loop run endlessly, so that it does not stop in a reasonable time for positive n.**

$\color{#1a7f37}{\textbf{Answer:}}$ The variable `i` starts from 1. With `i--`, the value becomes 0, -1, -2, and so on. It goes smaller and smaller, so it is always less than or equal to n (a positive number). The condition `i <= n` never becomes false, so the loop does not stop. In Java, an `int` that goes below its minimum value will jump to the biggest value, and then the condition becomes false. But this needs about 4 billion loops, so the program is practically stuck. I did not run this version.

> [!CAUTION]
> If a loop like this is already running, stop the program with Ctrl + C in the terminal. The update part of a loop must always move the variable toward the stopping condition.

#### 2.1.4 Commit and Push

```bash
git add Star25.java
git commit -m "Add Experiment 1: Star loop"
git push origin main
```

---

### 2.2 Experiment 2: Rectangle Star Pattern (Nested FOR)

In this experiment, I use a nested FOR loop to print a rectangle of stars. The number of rows and columns are entered separately. The outer loop controls the rows, and the inner loop controls the columns.

#### 2.2.1 Program Code Java

```java
package jobsheet8;
import java.util.Scanner;

public class Rectangle25 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter the number of rows: ");
        int rows = sc.nextInt();
        System.out.print("Enter the number of columns: ");
        int columns = sc.nextInt();

        for (int i = 1; i <= rows; i++) {        // outer loop: rows
            for (int j = 1; j <= columns; j++) { // inner loop: columns
                System.out.print("*");
            }
            System.out.println();                // new line after one row
        }
        sc.close();
    }
}
```

First, I made only the inner loop. With rows = 3 and columns = 6, it prints only one line, because there is no loop for the rows yet:

```
Enter the number of rows: 3
Enter the number of columns: 6
******
```

After I put it inside the outer loop and add `System.out.println();` after the inner loop, the rectangle is complete.

#### 2.2.2 Execution Result / Screenshot Output

Input rows = 3 and columns = 6:

```
Enter the number of rows: 3
Enter the number of columns: 6
******
******
******
```

Input rows = 4 and columns = 2:

```
Enter the number of rows: 4
Enter the number of columns: 2
**
**
**
**
```

Input rows = 1 and columns = 5:

```
Enter the number of rows: 1
Enter the number of columns: 5
*****
```

Comparing the three outputs: the number of lines is the same as `rows`, and the number of stars in one line is the same as `columns`. The first output is wide, the second is tall and narrow, and the third is only one line.

#### 2.2.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **Explain the function of the variables i and j in the program.**

$\color{#1a7f37}{\textbf{Answer:}}$

- `i` is the counter of the outer loop. It counts the rows, from 1 to `rows`.
- `j` is the counter of the inner loop. It counts the stars in one row, from 1 to `columns`.

For every value of `i`, the variable `j` runs from 1 to `columns` again. So every row gets the same number of stars.

$\color{#0969da}{\textbf{Question 2:}}$ **How many times are the outer loop, the inner loop, and the statement print("*") executed for rows = 4 and columns = 7?**

$\color{#1a7f37}{\textbf{Answer:}}$

| Part | Times executed | Reason |
|---|---|---|
| Outer loop | 4 times | It runs once for each row. |
| Inner loop | 4 times started, 7 times for each start (28 loops in total) | It starts again in every row, and each time it runs 7 times. |
| `print("*")` | 28 times | 4 rows x 7 columns. |

The `println()` is executed 4 times, one for each row.

$\color{#0969da}{\textbf{Question 3:}}$ **What happens if the bounds of the outer and inner loops are swapped (the outer loop uses columns and the inner loop uses rows)? Use rows = 3 and columns = 6 to explain.**

$\color{#1a7f37}{\textbf{Answer:}}$ The outer loop now runs 6 times (columns) and the inner loop prints 3 stars (rows) each time. So the program prints 6 lines with 3 stars in each line. The shape changes from 3 x 6 to 6 x 3. The total number of stars is still 18, but the rows and columns are exchanged.

```
Enter the number of rows: 3
Enter the number of columns: 6
***
***
***
***
***
***
```

$\color{#0969da}{\textbf{Question 4:}}$ **Explain the effect of removing System.out.println(); after the inner loop.**

$\color{#1a7f37}{\textbf{Answer:}}$ The cursor never moves to a new line. All the stars are printed in one long line. With rows = 3 and columns = 6, the program prints 18 stars on one line, and the shape is not a rectangle anymore.

```
Enter the number of rows: 3
Enter the number of columns: 6
******************
```

$\color{#0969da}{\textbf{Question 5:}}$ **Modify the program so that the printed character is #, then commit and push the changes to GitHub.**

$\color{#1a7f37}{\textbf{Answer:}}$ I change `System.out.print("*");` to `System.out.print("#");`.

```java
for (int j = 1; j <= columns; j++) {
    System.out.print("#");
}
```

```
Enter the number of rows: 3
Enter the number of columns: 6
######
######
######
```

```bash
git add Rectangle25.java
git commit -m "Add Experiment 2: Rectangle pattern"
git push origin main
```

---

### 2.3 Experiment 3: Debugging a Star Triangle - Nested WHILE

The starter code in this experiment is made with errors on purpose. My task is to find the errors and fix them without changing the WHILE loop to FOR. The target output for n = 5 is:

```
*
**
***
****
*****
```

#### 2.3.1 Starter Code (with errors)

```java
package jobsheet8;
import java.util.Scanner;

public class TriangleStart25 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter the value of n = ");
        int n = sc.nextInt();

        int i = 0;
        while (i <= n) {
            int j = 0;
            while (j < i) {
                System.out.print("*");
                j++;
            }
            i++;
        }
        sc.close();
    }
}
```

Actual output of the starter code:

```diff
  Enter the value of n = 3
- ******
```

```diff
  Enter the value of n = 5
- ***************
```

The output is wrong. All the stars are on one line. For n = 3 there are 6 stars (0 + 1 + 2 + 3), and for n = 5 there are 15 stars (0 + 1 + 2 + 3 + 4 + 5).

#### 2.3.2 Finding the Error with Debug Output

I add a temporary debug line after `while (i <= n) {`:

```java
while (i <= n) {
    System.out.print("[i=" + i + "] ");   // temporary debug
    int j = 0;
```

Output with n = 5:

```
Enter the value of n = 5
[i=0] [i=1] *[i=2] **[i=3] ***[i=4] ****[i=5] *****
```

From this output:

- **a.** The outer loop runs **6 times** (`i` = 0 to 5). The target has only 5 rows, so it is not the same.
- **b.** When `i = 0`, the program prints **0 stars**, because `j < 0` is false from the beginning. This is a wasted loop.
- **c.** All the characters are on a single line because there is no `System.out.println();` in the program. The cursor never goes to a new line.

#### 2.3.3 Fixing the Code Step by Step

**Fix a:** add `System.out.println();` after the inner loop, before `i++`.

```diff
  Enter the value of n = 5
+ 
  *
  **
  ***
  ****
  *****
```

The triangle shape appears now. But the first line is empty. It comes from `i = 0`, where the inner loop prints no star. So there is still one line without `*`.

**Fix b:** change the initialization of the outer loop from `int i = 0;` to `int i = 1;`. The condition `i <= n` stays the same. Now the loop runs exactly n times (`i` = 1 to n).

```
Enter the value of n = 5
*
**
***
****
*****
```

The output is the same as the target. After that, I delete the debug line and run the program again to confirm the result.

#### 2.3.4 Final Program Code (with Inverted Triangle)

The task asks me to print an inverted triangle after the first triangle. I write a second nested WHILE below the first one. The variable `i` is already declared, so I only write `i = n;` without `int`.

```java
package jobsheet8;
import java.util.Scanner;

public class Triangle25 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter the value of n = ");
        int n = sc.nextInt();

        // normal triangle
        int i = 1;
        while (i <= n) {
            int j = 0;
            while (j < i) {
                System.out.print("*");
                j++;
            }
            System.out.println();
            i++;
        }

        // inverted triangle
        i = n;
        while (i >= 1) {
            int j = 0;
            while (j < i) {
                System.out.print("*");
                j++;
            }
            System.out.println();
            i--;
        }
        sc.close();
    }
}
```

#### 2.3.5 Execution Result / Screenshot Output

```
Enter the value of n = 5
*
**
***
****
*****
*****
****
***
**
*
```

The first five lines are the normal triangle, and the last five lines are the inverted triangle. The second part is the same as the display in the jobsheet.

#### 2.3.6 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **Identify the mismatches in the initial output, and at least two fixes needed to produce a nested triangle pattern.**

$\color{#1a7f37}{\textbf{Answer:}}$ The mismatches in the initial output:

1. All the stars are printed on one line, not in rows.
2. The outer loop runs n + 1 times (from 0 to n), so there is one extra loop at `i = 0` that prints no star.
3. The total stars are 0 + 1 + ... + n, but they are not separated into rows.

The fixes:

1. Add `System.out.println();` after the inner loop (still inside the outer loop) so every row is on a new line.
2. Change the initialization of the outer loop from `i = 0` to `i = 1` so the loop runs exactly n times and there is no empty line.

$\color{#0969da}{\textbf{Question 2:}}$ **Explain the roles of the variables i and j. Why must the value of j be reset to 0 in every iteration of the outer loop? What happens if j is not reset?**

$\color{#1a7f37}{\textbf{Answer:}}$ The variable `i` is the row number (outer loop), and it is also the number of stars in that row. The variable `j` counts how many stars are already printed in the current row (inner loop).

`j` must be reset to 0 in every outer loop because every new row starts from zero stars. If `j` is not reset, it keeps the value from the previous row. For example, after row 1 the value of `j` is 1, and in row 2 the condition `j < i` is `1 < 2`, so the inner loop prints only one more star. As a result, every row has only one star. I tested this by moving `int j = 0;` outside the outer loop:

```
Enter the value of n = 5
*
*
*
*
*
```

> [!IMPORTANT]
> A variable that is used inside the inner loop must be reset (or declared) inside the outer loop. If not, it keeps the old value from the previous row.

$\color{#0969da}{\textbf{Question 3:}}$ **Explain the changes to the initialization, the condition, and the update of the outer loop that are needed to form the inverted triangle.**

$\color{#1a7f37}{\textbf{Answer:}}$

| Part | Normal triangle | Inverted triangle |
|---|---|---|
| Initialization | `i = 1` | `i = n` |
| Condition | `i <= n` | `i >= 1` |
| Update | `i++` | `i--` |

In the inverted triangle, the first row has the most stars (n), so `i` starts from n. Then `i` becomes smaller by 1 in every row until it reaches 1, so the last row has one star. Because `i` goes down, the condition must check the lower limit (`i >= 1`).

#### 2.3.7 Commit and Push

```bash
git add Triangle25.java
git commit -m "Add Experiment 3: Triangle with nested while"
git push origin main
```

---

### 2.4 Experiment 4: Case Study of Group Project Scores

In a group project, each group gets scores from several graders. The program reads the number of groups and the number of graders (the same for all groups). Then it calculates the average score of each group and finds the group with the highest average. The program uses three levels of loops without storing all the scores: a WHILE loop (outer) for the groups, a FOR loop (middle) for the graders, and a DO-WHILE loop (inner) to repeat an invalid score input.

#### 2.4.1 Program Code Java

```java
package jobsheet8;
import java.util.Scanner;

public class GroupScore25 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter the number of groups : ");
        int numGroups = sc.nextInt();
        System.out.print("Enter the number of graders: ");
        int numGraders = sc.nextInt();

        if (numGroups <= 0 || numGraders <= 0) {
            System.out.println("Groups and graders must be > 0.");
        } else {
            int groupNo = 1;
            double highestAverage = -1;
            int bestGroup = 0;

            while (groupNo <= numGroups) {
                System.out.println("Group " + groupNo);
                double totalScore = 0;

                for (int j = 1; j <= numGraders; j++) {
                    int score;
                    do {
                        System.out.print("  Score from Grader " + j + ": ");
                        score = sc.nextInt();
                        if (score < 0 || score > 100) {
                            System.out.println("  Score must be 0-100. Retry!");
                        }
                    } while (score < 0 || score > 100);
                    totalScore += score;
                }

                double averageScore = totalScore / numGraders;
                System.out.println("Group " + groupNo
                        + ": average score = " + averageScore);

                if (averageScore > highestAverage) {
                    highestAverage = averageScore;
                    bestGroup = groupNo;
                }

                groupNo++;
            }

            System.out.println("==============================");
            System.out.println("Best group      : " + bestGroup);
            System.out.println("Highest average : " + highestAverage);
        }
        sc.close();
    }
}
```

The part that I complete by myself is the IF block that compares `averageScore` with `highestAverage`. If the new average is bigger, I save it in `highestAverage` and save the group number in `bestGroup`.

> [!NOTE]
> The IF uses `>` and not `>=`. So if two groups have the same average, the group found first stays as the best group.

#### 2.4.2 Execution Result / Screenshot Output

Test with 3 groups and 2 graders. I enter the score 105 on purpose to test the validation:

```
Enter the number of groups : 3
Enter the number of graders: 2
Group 1
  Score from Grader 1: 80
  Score from Grader 2: 90
Group 1: average score = 85.0
Group 2
  Score from Grader 1: 75
  Score from Grader 2: 105
  Score must be 0-100. Retry!
  Score from Grader 2: 85
Group 2: average score = 80.0
Group 3
  Score from Grader 1: 90
  Score from Grader 2: 96
Group 3: average score = 93.0
==============================
Best group      : 3
Highest average : 93.0
```

The output is the same as in the jobsheet. When I enter 105, the program shows the error message and asks for the score of the same grader again.

Test with other values (2 groups and 3 graders):

```
Enter the number of groups : 2
Enter the number of graders: 3
Group 1
  Score from Grader 1: 70
  Score from Grader 2: 80
  Score from Grader 3: 90
Group 1: average score = 80.0
Group 2
  Score from Grader 1: 60
  Score from Grader 2: 100
  Score from Grader 3: 95
Group 2: average score = 85.0
==============================
Best group      : 2
Highest average : 85.0
```

Test with invalid input (number of groups = 0):

```
Enter the number of groups : 0
Enter the number of graders: 3
Groups and graders must be > 0.
```

#### 2.4.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **Why must totalScore be reset inside the outer loop, but highestAverage must not be reset for each group?**

$\color{#1a7f37}{\textbf{Answer:}}$ `totalScore` is the sum of scores of **one group**. Every new group must start from 0. If it is not reset, the scores of the previous group are added to the new group, and the average is wrong.

`highestAverage` is the best average from **all groups** until now. It must keep its value when the program moves to the next group, because the new average is compared with it. If it is reset for each group, the program forgets the best result before, and the last group would always be the best one.

$\color{#0969da}{\textbf{Question 2:}}$ **For 3 groups and 2 graders (without any invalid input), how many times is the body of the FOR loop executed in total?**

$\color{#1a7f37}{\textbf{Answer:}}$ **6 times.** The FOR loop runs 2 times (one for each grader) for every group, and there are 3 groups. So the total is 3 x 2 = 6 times.

$\color{#0969da}{\textbf{Question 3:}}$ **What happens if totalScore is declared as int and the average is calculated using integer division? Give an example of values.**

$\color{#1a7f37}{\textbf{Answer:}}$ If `totalScore` is `int` and `numGraders` is `int`, then `totalScore / numGraders` is integer division. The decimal part is cut, so the average is not exact. For example, two graders give 80 and 85. The total is 165, and the exact average is 82.5. But the program calculates `165 / 2 = 82`. I tested it:

```
Group 1
  Score from Grader 1: 80
  Score from Grader 2: 85
Group 1: average score = 82.0
```

The result is 82.0, not 82.5. This can also change which group is the best, because the small differences are lost. That is why `totalScore` is declared as `double`.

$\color{#0969da}{\textbf{Question 4:}}$ **Why is highestAverage given the initial value -1 rather than 0? Give an example of input that produces a wrong result if the initial value were 0.**

$\color{#1a7f37}{\textbf{Answer:}}$ The lowest possible average is 0 (all graders give 0). With the initial value -1, every average (even 0) is bigger than -1, so the first group is always recorded. If the initial value is 0, an average of 0 is not bigger than 0, so the group is never recorded.

Example input: 1 group, 2 graders, and both scores are 0. With `highestAverage = 0`:

```
Group 1: average score = 0.0
==============================
Best group      : 0
Highest average : 0.0
```

The program says that the best group is group 0, but group 0 does not exist. With the initial value -1, the program shows `Best group : 1`, which is correct.

$\color{#0969da}{\textbf{Question 5:}}$ **This program has three levels of loops. Name each type of loop and its role.**

$\color{#1a7f37}{\textbf{Answer:}}$

| Level | Loop | Role |
|---|---|---|
| Outer | WHILE | Processes the groups one by one, from group 1 to `numGroups`. |
| Middle | FOR | Reads the score from each grader of the current group (`numGraders` times). |
| Inner | DO-WHILE | Asks for the score again while it is outside 0-100. It runs at least once, because the score must be entered first before it can be checked. |

#### 2.4.4 Commit and Push

```bash
git add GroupScore25.java
git commit -m "Add Experiment 4: Group project scores"
git push origin main
```

---

## 3. ASSIGNMENT

The file names follow the rule in the jobsheet (student number 25): `Task125.java`, `Task225.java`, and `Task325.java`. All of them use only normal variables (accumulator and counter) and no array.

### 3.1 Assignment 1: Nested Number Pattern

The program prints a number pattern. Row 1 prints `1`, row 2 prints `1 2`, and so on until row n. After the pattern is finished, it shows the total of numbers that were printed.

#### 3.1.1 Program Code Java

```java
package jobsheet8;
import java.util.Scanner;

public class Task125 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter the value of n = ");
        int n = sc.nextInt();

        if (n < 1) {
            System.out.println("n must be at least 1.");
        } else {
            int totalPrinted = 0;

            for (int i = 1; i <= n; i++) {
                for (int j = 1; j <= i; j++) {
                    System.out.print(j);
                    if (j < i) {
                        System.out.print(" ");
                    }
                    totalPrinted++;
                }
                System.out.println();
            }

            System.out.println("Total numbers printed: " + totalPrinted);
        }
        sc.close();
    }
}
```

The outer loop `i` is the row number. The inner loop `j` prints the numbers from 1 to `i`. The variable `totalPrinted` is the counter, and it is increased every time a number is printed. The `if (j < i)` is used so that there is no extra space at the end of each row.

#### 3.1.2 Execution Result / Screenshot Output

```
Enter the value of n = 5
1
1 2
1 2 3
1 2 3 4
1 2 3 4 5
Total numbers printed: 15
```

Other tests:

```
Enter the value of n = 1
1
Total numbers printed: 1
```

```
Enter the value of n = 0
n must be at least 1.
```

| n | Total numbers printed | Calculation |
|---|---|---|
| 1 | 1 | 1 |
| 5 | 15 | 1 + 2 + 3 + 4 + 5 |
| 12 | 78 | 1 + 2 + ... + 12 |

> [!NOTE]
> The program counts the numbers that are printed, as in the jobsheet example (`Total numbers printed`). For n = 12, the number 10, 11, and 12 have two digits, but each of them is counted as one number.

---

### 3.2 Assignment 2: Multiplication Table

The program prints a multiplication table of size n x n with nested loops (n is at least 3). Each position shows the product of the row number and the column number. At the end, it shows the sum of all numbers in the table.

#### 3.2.1 Program Code Java

```java
package jobsheet8;
import java.util.Scanner;

public class Task225 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter the value of n = ");
        int n = sc.nextInt();

        if (n < 3) {
            System.out.println("n must be at least 3.");
        } else {
            int total = 0;

            for (int i = 1; i <= n; i++) {
                for (int j = 1; j <= n; j++) {
                    int result = i * j;
                    System.out.printf("%4d", result);
                    total += result;
                }
                System.out.println();
            }

            System.out.println("Total of all numbers: " + total);
        }
        sc.close();
    }
}
```

> [!TIP]
> `%4d` prints an integer with a width of 4 characters, aligned to the right. So the numbers of one digit and two digits are in the same columns.

#### 3.2.2 Execution Result / Screenshot Output

```
Enter the value of n = 4
   1   2   3   4
   2   4   6   8
   3   6   9  12
   4   8  12  16
Total of all numbers: 100
```

The result is the same as the example in the jobsheet. Other tests:

```
Enter the value of n = 6
   1   2   3   4   5   6
   2   4   6   8  10  12
   3   6   9  12  15  18
   4   8  12  16  20  24
   5  10  15  20  25  30
   6  12  18  24  30  36
Total of all numbers: 441
```

```
Enter the value of n = 2
n must be at least 3.
```

Checking the total for n = 4: the sum of each row is 10, 20, 30, and 40, so the total is 10 + 20 + 30 + 40 = 100. For n = 6, the total is 21 + 42 + 63 + 84 + 105 + 126 = 441.

---

### 3.3 Assignment 3: Sales Recap for Several Stores

A shopping center has several stores. Each store serves some customers, and each customer buys some items. The program shows the total customers and total items of each store, the total items of all stores, and the store with the most items. If there is a tie, the store with the smallest number is chosen.

#### 3.3.1 Program Code Java

```java
package jobsheet8;
import java.util.Scanner;

public class Task325 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter the number of stores: ");
        int numStores = sc.nextInt();

        if (numStores < 1) {
            System.out.println("The number of stores must be at least 1.");
        } else {
            int allItems = 0;
            int maxItems = -1;
            int bestStore = 0;

            for (int store = 1; store <= numStores; store++) {
                System.out.println("Store " + store);

                int numCustomers;
                do {
                    System.out.print("  Number of customers: ");
                    numCustomers = sc.nextInt();
                    if (numCustomers < 0) {
                        System.out.println("  Must not be negative. Retry!");
                    }
                } while (numCustomers < 0);

                int storeItems = 0;
                for (int c = 1; c <= numCustomers; c++) {
                    int items;
                    do {
                        System.out.print("  Items bought by customer " + c + ": ");
                        items = sc.nextInt();
                        if (items < 0) {
                            System.out.println("  Must not be negative. Retry!");
                        }
                    } while (items < 0);
                    storeItems += items;
                }

                System.out.println("Store " + store + " - customers: " + numCustomers
                        + ", total items: " + storeItems);

                allItems += storeItems;
                if (storeItems > maxItems) {
                    maxItems = storeItems;
                    bestStore = store;
                }
            }

            System.out.println("Total items across all stores: " + allItems);
            System.out.println("Store with the most items: " + bestStore);
        }
        sc.close();
    }
}
```

How the program works:

1. The outer FOR loop processes one store at a time.
2. A DO-WHILE loop reads the number of customers, and repeats the input if the value is negative.
3. The inner FOR loop reads the items of each customer. A DO-WHILE loop is used again to reject a negative number. The items are added to `storeItems`.
4. After one store is finished, the program shows its summary, adds `storeItems` to `allItems`, and checks if this store has more items than `maxItems`.
5. `maxItems` starts from -1, so a store with 0 items can still be recorded. The condition uses `>`, so when two stores have the same total, the smaller store number stays.

> [!NOTE]
> The jobsheet says to use only normal variables and not to save the data one by one. So the program shows the summary of each store right after the data of that store is entered. The total and the best store are shown at the end.

#### 3.3.2 Execution Result / Screenshot Output

Test with the example from the jobsheet:

```
Enter the number of stores: 2
Store 1
  Number of customers: 2
  Items bought by customer 1: 3
  Items bought by customer 2: 2
Store 1 - customers: 2, total items: 5
Store 2
  Number of customers: 3
  Items bought by customer 1: 1
  Items bought by customer 2: 4
  Items bought by customer 3: 2
Store 2 - customers: 3, total items: 7
Total items across all stores: 12
Store with the most items: 2
```

The summary is the same as the expected result in the jobsheet.

Test with a negative input, a store with 0 customers, and a tie (store 1 and store 3 both have 7 items):

```
Enter the number of stores: 3
Store 1
  Number of customers: 2
  Items bought by customer 1: 4
  Items bought by customer 2: -1
  Must not be negative. Retry!
  Items bought by customer 2: 3
Store 1 - customers: 2, total items: 7
Store 2
  Number of customers: 0
Store 2 - customers: 0, total items: 0
Store 3
  Number of customers: 1
  Items bought by customer 1: 7
Store 3 - customers: 1, total items: 7
Total items across all stores: 14
Store with the most items: 1
```

The negative number -1 is rejected and asked again. Store 2 has no customers, so it has 0 items and the program does not ask for any items. Store 1 and store 3 have the same total (7), so the program chooses store 1, the smaller number.

Test with an invalid number of stores:

```
Enter the number of stores: 0
The number of stores must be at least 1.
```

#### 3.3.3 Commit and Push

```bash
git add Task125.java Task225.java Task325.java
git commit -m "Add assignments 1 to 3"
git push origin main
```

---

## 4. CONCLUSION

From this practicum, I learn that a nested loop is a loop inside another loop. The inner loop runs completely every time the outer loop runs one time. So if the outer loop runs 4 times and the inner loop runs 7 times, the statement inside the inner loop is executed 28 times.

In the pattern programs, the outer loop controls the rows and the inner loop controls the stars or numbers in one row. The `println()` must be placed after the inner loop, but inside the outer loop. The variable of the inner loop must start again from the beginning in every row. In the debugging experiment, I learn that a debug print can help to find the error, and that wrong starting values and a missing `println()` change the shape of the output. In the case studies, a variable that must keep its value (like `highestAverage`) is declared outside the loop, and a variable for one round only (like `totalScore`) is reset inside the loop.
