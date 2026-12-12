# Hangman Game (Java Strings and Characters Project)

A console-based **Hangman** game and file-based test runner in Java.

## Project Links

- [ **Presentation**
](https://docs.google.com/presentation/d/1eBDTSnKNLjzOg9TSs7F-uqogegv368ua_1P-Bc7qk3k/edit?slide=id.p1#slide=id.p1)
- [ **Video Walkthrough**](https://drive.google.com/file/d/1G-vrzypKu4BwAmF7ldjLrBjnimYh5kmE/view?usp=drive_link)

## Overview

### Design & Architecture
`HangmanGame.java` is split into 11 focused methods (`cleanText`, `pickWord`, `createMask`, `isSingleLetter`, `alreadyUsed`, `revealLetter`, `isSolved`, `formatSpacedMask`, `playGame`, `runSingleTestCase`, and `runTests`). It supports two modes:
- **Interactive Mode:** Reads a word choice from the console and runs a loop up to `MAX_WRONG = 6` mistakes.
- **Test Runner Mode:** Reads input files (`test01_in.txt`–`test10_in.txt`), simulates gameplay, and compares the output against expected files (`test01_out.txt`–`test10_out.txt`).

### Challenges & Improvements
- **Input Cleaning & Validation:** Users may type extra spaces, lowercase letters, numbers, symbols, empty lines, or multiple characters instead of a single letter.
- **Duplicate Guesses & Repeated Letters:** Re-entering an already used letter must not count as a new mistake, while a matching letter must reveal every matching position in the word.
- **Future Improvements:** Add a word list file loader, difficulty levels, and score history saving.

## Algorithms & Data Structures

- **`String` & `char`:** Used with `Scanner`, `trim()`, `toUpperCase()`, `length()`, `charAt()`, and `indexOf()` to normalize input, check single-character guesses, track used letters, and search for matches.
- **`Character`:** Used with `Character.isLetter()` and `Character.isDigit()` to validate player input and menu choices.
- **`StringBuilder`:** Used as a mutable character sequence (`append()`, `setCharAt()`, `indexOf()`, `toString()`) to build and update the hidden word mask (`_`) without creating unnecessary string objects.
- **Arrays (`String[]`) & Linear Scan:** Stores candidate words and loops over indices `0` to `length() - 1` to update matching letters and format spaced output.

## Test Cases

Ten test cases are stored in the [tests](tests) directory (`test01_in.txt`–`test10_in.txt` and `test01_out.txt`–`test10_out.txt`), covering normal wins, last-attempt wins, losses, repeated letters in a word, duplicate guesses, spaces/case differences, invalid characters, multi-letter input, and a one-letter word.

## Screenshots

- **Interactive Game:** ![Interactive Hangman gameplay in console]![play_game.png](Screenshots/play_game.png)
- **Test Runner Output:** ![Automated test suite passing 10/10 tests]![tests.png](Screenshots/tests.png)