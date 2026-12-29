# Arithmetic Challenge Game

A console-based arithmetic quiz game written in C — short, repeatable rounds with instant feedback, a revision list for mistakes, and a session score record.

**Course:** U25RCSG01 – C Programming · **Team:** TTitans (Project 14) · KPR Institute of Engineering and Technology, Department of ECE, Academic Year 2026–2027
**Project guide:** Dr Dheerajlal

📄 Full report: [Arithmetic_Challenge_Game_Report.pdf](Arithmetic_Challenge_Game_Report.pdf)

## Overview

Traditional worksheet practice gives no immediate feedback, and learners don't know which questions to revise. This game makes arithmetic practice interactive: it generates random questions, checks each answer instantly, shows the correct answer when you're wrong, and summarises your performance at the end of every round — no internet connection needed.

## Features

- **Personalised play** — your name appears in welcome, result and goodbye messages
- **Three difficulty levels** — Easy (values up to 10), Medium (up to 50), Hard (up to 100)
- **Five operation choices** — addition, subtraction, multiplication, division, or mixed
- **10 random questions per round**, freshly generated every time
- **Instant feedback** — correct answers earn 1 mark; wrong answers show the correct result
- **Revision list** — every question you missed is listed after the round
- **Session summary** — rounds played, total score, best score and overall percentage
- **Input validation** — blank names, letters, decimals and out-of-range choices are rejected and re-prompted

Smart question generation avoids negative subtraction results (operands are swapped when needed) and fractional division results (the dividend is built from a chosen divisor × quotient, so division always has a whole-number answer).

## Tech

- **Language:** C (ISO C99), single source file `arithmetic_challenge.c` (362 lines, 13 user-defined functions + `main()`)
- **Headers:** `stdio.h`, `stdlib.h`, `string.h`, `time.h`
- **Concepts demonstrated:** I/O, operators, conditionals, loops, arrays, strings, structures, pointers, user-defined functions, random number generation

## Build & run

```bash
gcc -Wall -Wextra -std=c99 -pedantic arithmetic_challenge.c -o ac
./ac
```

## Testing

21 test cases reported as passed, covering difficulty/operation combinations, blank-name and invalid-input handling, replay flow, random-question validity, and a clean GCC compile with warning flags enabled (0 errors, 0 warnings).

## Team TTitans

- S S Ragav
- Rakshit B M
- Nigil M A
- Mohammed Ashiq K

## Future enhancements

Timer with speed bonuses, file-based score history, a graphical interface, adaptive question selection, and a multi-player leaderboard.
