# Practice Assignment: Module 10 - Random and Memory

## Overview

This assignment provides an opportunity to apply the concepts covered in this module by writing Python programs using the `random` module and timing tools.

You will complete:

- One problem from Section 1 – Random Number Generation
- One problem from Section 2 – Timing and Performance

---

## ▶️ Start Here

Before you begin, watch the walkthrough video below for guidance on how to approach this assignment.

*[Insert walkthrough video about completing programming assignments]*

---

## 🚀 GitHub Classroom

Open the GitHub Classroom assignment using the link below.

**GitHub Classroom Assignment**

[INSERT ASSIGNMENT LINK]

> WARNING: Submit the **repository** URL in the LMS (Blackboard), not a Codespaces / `github.dev` link (those are private to you).

---

## 📋 Assignment Requirements

Complete:

- One problem from Section 1 – Random Number Generation
- One problem from Section 2 – Timing and Performance
- Follow PEP 8 coding conventions
- Test your code with multiple inputs
- Include the required AI Disclaimer
- Commit and push your work to GitHub
- Submit your GitHub repository URL in Blackboard

---

## 📁 File Naming

Each problem should be saved as a separate Python file.

| Problem | File Name |
|---------|-----------|
| Random Password Generator | `program1a.py` |
| Card Shuffler | `program1b.py` |
| Typewriter Effect | `program2a.py` |
| Gregory-Leibniz Pi Calculation | `program2b.py` |

---

## 🤖 AI Usage Disclosure

**CRITICAL:** Each Python file must begin with an AI Disclaimer. The autograder will look for this exact text and check the content after it.

Choose the statement that best reflects how AI was (or was not) used while completing your assignment.

### Examples of AI Disclaimers (choose the most appropriate or write your own)

**No AI Use:**

```text
# AI Disclaimer: This code was written without the use of AI tools.
# Any assistance received was from course materials, textbooks, or instructor guidance only.
```

**Minimal AI Use (e.g., syntax help, debugging):**

```text
# AI Disclaimer: This code was written with minimal AI assistance.
# Used AI for: syntax checking and debugging only.
# Core logic and problem-solving approach are my own work.
```

**Moderate AI Use (e.g., code structure, algorithm suggestions):**

```text
# AI Disclaimer: This code was written with moderate AI assistance.
# Used AI for: code structure suggestions and algorithm guidance.
# I implemented the solutions and modified the AI suggestions to fit the requirements.
```

**Extensive AI Use (e.g., significant code generation):**

```text
# AI Disclaimer: This code was written with extensive AI assistance.
# Used AI for: code generation, debugging, and optimization.
# I reviewed, tested, and modified all AI-generated code to ensure it meets requirements.
```

**Unacceptable AI Use (e.g., "vibe coding" without learning):**

```text
# AI Disclaimer: This code was written with extensive AI assistance.
# Used AI for: complete code generation to pass autograder.
# I copied the code without understanding it, just to get a green checkmark.
# I didn't actually learn anything from this assignment.
```

Your program code starts here...

---

## 💻 Programming Problems

### Section 1 - Random Number Generation (Choose One)

#### Problem 1a: Random Password Generator

Create a password generator that creates random passwords with customizable options.

**Requirements:**

- Write a function that generates a random password of a given length
- Allow options to include/exclude numbers and symbols
- Use `random.choice()` to select random characters
- Generate and display 3 different passwords with different settings

#### Problem 1b: Card Shuffler

Simulate a deck of cards and shuffle it using the random module.

**Requirements:**

- Create a standard 52-card deck (13 ranks × 4 suits)
- Use `random.shuffle()` to shuffle the deck
- Deal 5 cards to each of 2 players
- Display each player's hand
- Use `random.seed()` to make the shuffle reproducible

---

### Section 2 - Timing and Performance (Choose One)

#### Problem 2a: Typewriter Effect

Create a typewriter effect that prints characters one at a time with timing.

**Requirements:**

- Write a function that takes a string and prints each character one at a time with a small pause (e.g., `time.sleep(0.05)`) between each character
  - Hint: Use `print(char, end="")` so the output stays on the same line
- Allow the user to type in a message (`input()`)
- Use your function to print out the user's message in typewriter style
- Use `time.perf_counter()` to measure the total time taken to type out the whole string
- After the function finishes, print out the elapsed time in seconds

#### Problem 2b: Gregory-Leibniz Pi Calculation

Calculate pi using the Gregory-Leibniz series.

**Requirements:**

- Write a function that takes in `n` (the number of terms) and returns an approximation of pi using the Gregory-Leibniz series:
  - Formula: pi = 4/1 - 4/3 + 4/5 - 4/7 + 4/9 - ...
- Ask the user to input how many terms to use
- Call your function with the user's input, report the calculated value of pi
- Use `time.perf_counter()` to measure how long the calculation takes
- After showing the result, leave a comment in your code about:
  - How large `n` needs to be to get the first 5 digits (3.1415) of pi correct
  - And how long that calculation took on your machine

---

## 📤 Submission Instructions

1. Complete the required programming problems.
2. Commit and push your files to GitHub.
3. Copy your GitHub repository URL.
4. Submit the repository URL in Blackboard.

---

## ✅ Submission Checklist

- ☐ Completed one Random Number Generation problem
- ☐ Completed one Timing and Performance problem
- ☐ Correct file names
- ☐ AI Disclaimer included
- ☐ Code follows PEP 8 conventions
- ☐ Code tested with multiple inputs
- ☐ Repository pushed to GitHub
- ☐ Repository URL submitted in Blackboard
