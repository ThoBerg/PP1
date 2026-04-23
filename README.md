# PP1

## Goal
All PPn practical exercises share a common purpose: to help you demonstrate—step by step—that you followed and understood the content presented in the weekly lectures. This ongoing feedback loop allows me, as your lecturer, to monitor your personal progress.

In this first exercise, your goal is to demonstrate an understanding of digital computation: specifically, how to map elements of an input set to an output set. We'll begin with simple mappings and gradually increase the difficulty.

**Important:** Start a stopwatch when you begin and work uninterruptedly for 90 minutes. Once time is up, stop immediately and document the point where you had to pause.

---

## Workflow
Each exercise will follow the same basic workflow:

1. **Fork** the repository
2. **Modify and Commit** your solution
3. **Submit your link for Review**

### Step 1: Fork the Repository
A fork is a personal copy of this repository under your own GitHub account. You can edit and manage it freely. Even if you make mistakes, you can always restart or revisit your progress.

To fork this repository:

1. Create a GitHub account (you may use your university email).
2. Open this project in your browser.
3. Click the `Fork` button in the top-right corner:

   ![Fork-Button](./assets/fork.png)

---

4. Scroll down in the dialog and click `Create fork`:

   ![Create fork-Button](./assets/create_fork.png)

---

### Step 2: Modify and Commit
A **commit** is a saved snapshot of your work.

1. Navigate to the `README.md` file.
2. Click the pencil icon to edit the file:

   ![Pencil-Button](./assets/pencil.png)

---

3. Use the built-in editor to make changes.
4. Click `Commit changes` when done:

   ![Commit-Button](./assets/commit_button.png)

---

Add a meaningful comment about what you did and how long it took. 
"Die README von PP1 gelesen und hoffentlich auch verstanden, bearbeitungszeit liegt bei ca. 80 Minuten"

### Step 3: Submit for Review
If you get stuck, visit the discussions forum:
[https://github.com/MaxClerkwell/PP1/discussions](https://github.com/MaxClerkwell/PP1/discussions)

When you have finished working, in Moodle, click "Add solution" and submit the link to your repository.

---

## Tasks

### Task 1: Mapping Symbols to Binary
Fill out the following table, mapping decimal numbers `0` through `15` to their binary representations:

| Decimal | Binary Representation |
|---------|------------------------|
| 0       | 0000                   |
| 1       | 0001                   |
| 2       | 0010                   |
| 3       | 0011                   |
| 4       | 0100                   |
| 5       | 0101                   |
| 6       | 0110                   |
| 7       | 0111                   |
| 8       | 1000                   |
| 9       | 1001                   |
| 10      | 1010                   |
| 11      | 1011                   |
| 12      | 1100                   |
| 13      | 1101                   |
| 14      | 1110                   |
| 15      | 1111                   |

**How many binary digits (bits) are needed?**

Um die Anzahl der benötigten Bits zu bestimmen, überlegt man, wie viele verschiedene Werte dargestellt werden müssen. 
Für n Bits gilt: Mit n Bits kann man 2^n verschiedene Zustände darstellen.

Beispiel: Für die Dezimalzahlen 0 bis 15 benötigt man 16 verschiedene Zustände.
Man sucht also das kleinste n, für das 2^n ≥ 16 gilt.

2^3 = 8  → zu wenig
2^4 = 16 → ausreichend

Daher werden 4 Bits benötigt, um alle Werte von 0 bis 15 darzustellen.

---

### Task 2: Mapping Binary to Binary
Digital processors implement **logical functions** using **logic gates** like NAND, AND, OR, etc.
These functions map binary input sets (voltages) to binary outputs.

Refer to the truth table of a 1-bit full adder:

| C<sub>in</sub> | B | A | Sum (S) | C<sub>out</sub> |
|--------------|---|---|---------|-----------------|
| 0            | 0 | 0 | 0       | 0               |
| 0            | 0 | 1 | 1       | 0               |
| 0            | 1 | 0 | 1       | 0               |
| 0            | 1 | 1 | 0       | 1               |
| 1            | 0 | 0 | 1       | 0               |
| 1            | 0 | 1 | 0       | 1               |
| 1            | 1 | 0 | 0       | 1               |
| 1            | 1 | 1 | 1       | 1               |

> Simulate this adder using NAND gates:
[Full Adder NAND CircuitVerse Project](https://circuitverse.org/users/305021/projects/full-adder-nand-990621f6-993b-4676-a1b5-2a31aae451ce)

#### Your Task
Create a truth table for a **2-bit adder** without carry-in. What are the possible inputs and outputs?

| A1 A0 | B1 B0 | Decimal A | Decimal B | Sum (Decimal) | C_out | S1 S0 |
|-------|--------|------------|------------|----------------|--------|--------|
| 00    | 00     | 0          | 0          | 0              | 0      | 00     |
| 00    | 01     | 0          | 1          | 1              | 0      | 01     |
| 00    | 10     | 0          | 2          | 2              | 0      | 10     |
| 00    | 11     | 0          | 3          | 3              | 0      | 11     |
| 01    | 00     | 1          | 0          | 1              | 0      | 01     |
| 01    | 01     | 1          | 1          | 2              | 0      | 10     |
| 01    | 10     | 1          | 2          | 3              | 0      | 11     |
| 01    | 11     | 1          | 3          | 4              | 0      | 100 → C_out=1, S1S0=00 |
| 10    | 00     | 2          | 0          | 2              | 0      | 10     |
| 10    | 01     | 2          | 1          | 3              | 0      | 11     |
| 10    | 10     | 2          | 2          | 4              | 0      | 100 → C_out=1, S1S0=00 |
| 10    | 11     | 2          | 3          | 5              | 0      | 101 → C_out=1, S1S0=01 |
| 11    | 00     | 3          | 0          | 3              | 0      | 11     |
| 11    | 01     | 3          | 1          | 4              | 0      | 100 → C_out=1, S1S0=00 |
| 11    | 10     | 3          | 2          | 5              | 0      | 101 → C_out=1, S1S0=01 |
| 11    | 11     | 3          | 3          | 6              | 0      | 110 → C_out=1, S1S0=10 |


---

### Task 3: Boolean Equations via Karnaugh Maps
Use the [K-Map method](https://github.com/STEMgraph/4b957490-badf-4264-b9f2-1b5aa370f36e) to derive Boolean equations for each output bit in your 2-bit adder.

1. Fill out Karnaugh Maps
2. Write down an equation for each cell marked `1`
3. Combine them using OR gates
4. Minimize the equations

<details>
<summary>The final functions</summary>

Q<sub>0</sub> = A<sub>0</sub> XOR B<sub>0</sub>

Q<sub>1</sub> = A<sub>1</sub> XOR B<sub>1</sub> XOR (A<sub>0</sub> AND B<sub>0</sub>)

C<sub>out</sub> = (A<sub>1</sub> AND B<sub>1</sub>) OR (A<sub>1</sub> AND A<sub>0</sub> AND B<sub>0</sub>) OR (B<sub>1</sub> AND A<sub>0</sub> AND B<sub>0</sub>)

</details>

---

### Task 4: Circuit Implementation
Using your Boolean equations, build a logic network in [CircuitVerse](https://circuitverse.org) that implements at least one bit of the adder.

<details>
<summary>Your solution</summary>
A share link to your solution goes here: <a href=".................">Link!</a>

Beim Anlegen eines Accounts auf CircuitVerse kam es leider zu Serverproblemen, sodass ich mich zeitweise nicht registrieren bzw. anmelden konnte.


<img width="1411" height="596" alt="grafik" src="https://github.com/user-attachments/assets/668fbe0b-bf64-4cce-a4f7-73408156417f" />

   
</details>

---

**Remember:** Stop working after 90 minutes and record where you stopped!

