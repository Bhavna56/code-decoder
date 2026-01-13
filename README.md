# Morse Code Decoder (Ambiguous Decoding)

## Objective
The objective of this program is to decode an encrypted message consisting of
dots (`.`) and underscores (`_`).  
Due to the absence of separators between encoded letters, the encrypted message
may have **multiple valid decodings**.

The program generates **all possible valid decoded strings** and prints them
in **alphabetical order**.

---

## Problem Statement
Alice encrypts a message using a predefined mapping of letters (A–Z) to dot (`.`)
and underscore (`_`) sequences.  
Bob receives only the encrypted string without any separators, making the
decoding ambiguous.

The task is to find **all possible original messages** that could have produced
the given encrypted string.

---

## Encoding Rules
Each letter is encoded as follows:
A = ._ B = ... C = .. D = ..
E = . F = ... G = . H = ....
I = .. J = . K = . L = ...
M = __ N = . O = ___ P = .__.
Q = . R = .. S = ... T = _
U = .. V = ... W = .__ X = ..
Y = ._ Z = __..


---

## Input
A single line string consisting of `.` and `_`.

Example:
_.__.

---

## Output
All possible decoded strings that fully match the encrypted input,  
printed **one per line** in **alphabetical order**.

Example Output:
KN
KTE
NG
NME
NTN
NTTE
TAN
TATE
TEG
TEME
TETN
TETTE
TP
TWE
YE

---

## Approach

- Use **Depth First Search (Backtracking)**
- At each position in the encrypted string:
  - Try matching every possible letter code
  - Move forward if a match is found
- If the entire string is consumed, store the decoded word
- Sort all valid decodings before printing

---

## Time and Space Complexity

- **Time Complexity:** Exponential in the worst case, as all possible partitions
  of the string are explored.
- **Space Complexity:** O(n) for recursion depth, where `n` is the length of the
  encrypted string.

---

## Language Used
Python 3

## Conclusion
This program demonstrates the use of recursion and backtracking to solve a
problem involving ambiguous decoding and string matching.


