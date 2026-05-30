# FCAIH PP Project — Parallel Text Processing (Java)

A Java desktop application that demonstrates **parallel processing** by splitting a text file into chunks and processing them concurrently using a thread pool. Counts **words, letters, spaces, and vowels** with per-thread visualization.

## Tech Stack

- **Language:** Java (standard edition)
- **GUI:** Java Swing (`JFrame`, `JPanel`, `JTextArea`, `JSpinner`, `JButton`)
- **Concurrency:** `ExecutorService`, `Future`, `Callable`
- **Build:** None (single file, compiled with `javac`)
- **Documentation:** UML activity + sequence diagrams

## Features

- **Parallel processing** — Text is split into N chunks processed by N threads simultaneously
- **Swing GUI** — Interactive thread count selection (1-100) via JSpinner
- **Per-thread visualization** — Each thread's text chunk shown in its own labeled panel
- **Four metrics** — Simultaneously counts words, letters, spaces, and vowels
- **Result aggregation** — All thread results combined and displayed

## How It Works

1. Reads a text file from disk
2. User selects the number of threads via the GUI
3. Text is split evenly into N chunks (word-boundary aware)
4. A fixed thread pool processes each chunk in parallel
5. Each thread counts: words (by whitespace splitting), letters (`Character.isLetter()`), vowels (`AEIOUaeiou`), spaces
6. Results are aggregated and displayed with per-chunk panel views

## File Structure

```
FCAIH_PP_Project/
├── Main.java                              # GUI application (single file)
├── Parallel Processing Project Code.txt   # Full code listing (GUI + CLI versions)
├── Parallel Processing Project Documentation.txt  # Project documentation
├── Activity Diagram.png / .pdf            # UML Activity Diagram
├── Sequance Diagram.png / .pdf            # UML Sequence Diagram
└── README.md
```

## Running

```bash
javac Main.java
java Main
```
