# PEVŠ ZAPR 2026 – Semester Project 2

# 🛰️ BLACK BOX – Investigating the Vega-7 Mission

![C17](https://img.shields.io/badge/language-C17-blue)
![Deadline](https://img.shields.io/badge/deadline-31.12.2026-red)

*Slovenská verzia zadania: [README.md](README.md)*

## Story

Remember the mission control centre from the first project? Your simulator helped plan the supplies for the ship
**Vega-7**, and the mission launched. For several weeks everything looked fine, but then the ship stopped responding.

A rescue expedition recovered the ship's **black box**. It is an onboard recorder that, at the end of every day, saved
the number of crew members, the remaining food and oxygen supplies, the cabin temperature and the reported event. Part
of the record was damaged in the accident.

Mission control appoints you to the **investigation committee**. Your task is to write a program that loads the record,
checks its integrity, compares it with the consumption model from the first project and reveals where something
happened that should not have happened. Numbers never lie. If the ship consumed more than it should have, there is a
cause somewhere.

Three black box records are attached to the assignment:

| File                       | Description                                                                                 |
|----------------------------|---------------------------------------------------------------------------------------------|
| `data/vega7_training.csv`  | A short training record from a test flight. Everything is fine, so it is good for first attempts. |
| `data/vega7_leak.csv`      | A record from a mission that ended early. What happened to the oxygen?                      |
| `data/vega7_mystery.csv`   | A long, partially damaged record of the real mission. It hides a mystery for your program to reveal. |

## Goal of the Assignment

The goal is to implement a console application (CLI – command line interface) in C that:

- loads a black box record from a **CSV file** whose number of lines is not known in advance,
- stores the valid records in **dynamically allocated arrays** that grow while the file is being loaded,
- detects and reports **corrupted lines**,
- finds **anomalies** in supply consumption and temperature,
- lets the investigator explore the record using **interactive commands** while the program runs,
- always saves a **final report** to a **file** when it exits.

The assignment mainly practises the topics of exercises 1 to 7: control flow, loops, functions, pointers and arrays,
working with files and dynamic memory allocation.

Example run:

```bash
./bin/blackbox --help
```

## Black Box Record Format

The record is a text CSV file. Values on a line are separated by commas. The first line is always the header:

```text
day,crew,food,oxygen,temperature,event
```

Every following line describes the state of the ship **at the end of one day**:

| Column        | Meaning                                      | Valid value                                               |
|---------------|----------------------------------------------|-----------------------------------------------------------|
| `day`         | Mission day number.                          | Integer from `0` to `1000000`, greater than in the previous valid record. |
| `crew`        | Number of crew members registered that day.  | Integer from `1` to `100`.                                |
| `food`        | Remaining food supply.                       | Integer from `0` to `1000000`.                            |
| `oxygen`      | Remaining oxygen supply.                     | Integer from `0` to `1000000`.                            |
| `temperature` | Cabin temperature in °C.                     | Decimal number from `-100` to `100`, e.g. `21.5`.         |
| `event`       | Event reported by the onboard system.        | One of `START`, `OK`, `STORM`, `RESUPPLY`.                |

Meaning of the events:

- `START` – initial state of the mission (usually day `0`),
- `OK` – a regular day,
- `STORM` – a solar storm occurred that day,
- `RESUPPLY` – a supply ship docked that day; it replenished the supplies and may have changed the number of crew
  members.

Example of the beginning of a file:

```text
day,crew,food,oxygen,temperature,event
0,3,45,90,21.0,START
1,3,42,84,21.2,OK
2,3,39,78,21.5,OK
3,3,36,72,21.3,OK
4,3,33,60,22.4,STORM
```

### Corrupted Lines

A line is **corrupted** if at least one of the following is true:

- it does not have exactly 6 values (this also applies to an empty line in the middle of the file),
- a numeric value is not written in the allowed form (see below), e.g. `1x7` or an empty value,
- a value is outside the valid range from the table above,
- the event is not one of the four allowed values,
- the day number is not greater than the day number of the previous **valid** record (e.g. a duplicate day).

A corrupted line is not included in the analysis. The program remembers its **line number in the file** (the header
is line 1) and lists it in the integrity report. A corrupted line is not a program error, it is a normal part of the
investigation.

Allowed form of numbers in the record:

- **Integers** (`day`, `crew`, `food`, `oxygen`) consist **only of the digits** `0`–`9`. They must not contain spaces,
  a sign (`+`, `-`) or any other characters.
- **Temperature** has the form: an optional `-` sign, at least one digit and optionally a dot followed by **exactly
  one** digit. Valid examples are `21`, `21.5`, `-3.5`. Invalid examples are ` 21.5` (space), `+21.5`, `21.`, `.5`,
  `21.55`, `2.15e1`, `nan` or `inf`.

The program must correctly handle files with both `\n` (Linux, macOS) and `\r\n` (Windows) line endings. You may assume
that no line is longer than 255 characters. Ignore empty lines at the end of the file; they are not counted as
record lines either. An empty line that is followed by a non-empty line later in the file is a corrupted line.

## Consumption Model and Analysis Rules

The program compares the record with the consumption model from the first project:

- Each crew member consumes **1 unit of food per day**.
- Each crew member consumes **2 units of oxygen on a regular day** and **4 units of oxygen on a solar storm day**
  (`STORM`).

The analysis goes through the valid records in the order in which they appear in the file. For each record it performs
the checks in this order:

1. **Temperature check** – if the temperature is lower than the lower limit or higher than the upper limit (by default
   `18.0` to `26.0` °C), a `TEMPERATURE` anomaly is created. This check is performed for every valid record, including
   the first one.
2. **Continuity check** – the first valid record is not compared with anything and no further checks are performed for
   it. If the day of a record does not immediately follow the day of the previous valid record, a `GAP` anomaly
   (missing days) is created and **the consumption check is not performed for this record**.
3. **Consumption check** – not performed for a day with the `RESUPPLY` event, because supplies are replenished on that
   day. For all other days the program calculates:

```text
actual consumption    = supply in the previous record − supply in the current record
expected consumption  = according to the model, for the crew size and event of the CURRENT record
deviation             = actual consumption − expected consumption
```

The deviation is calculated separately for food and for oxygen. If the absolute value of **at least one** of the
deviations is greater than the tolerance (by default `0`), one consumption anomaly is created. The program determines
its type from the food deviation `dF` and the oxygen deviation `dO`:

| Type          | Condition                                                   | Meaning                                         |
|---------------|-------------------------------------------------------------|-------------------------------------------------|
| `STOWAWAY`    | `dF > 0` and `dO == dF × 2` (on a `STORM` day: `dO == dF × 4`) | There are `dF` unregistered persons on board.   |
| `OXYGEN_LEAK` | `dO > 0` and `dF == 0`                                      | Oxygen is leaking.                              |
| `FOOD_LOSS`   | `dF > 0` and `dO == 0`                                      | Food is disappearing.                           |
| `MISMATCH`    | none of the previous conditions                             | Another discrepancy (e.g. a negative deviation). |

The conditions are evaluated from top to bottom and the first one that holds applies.

> Example: crew of 4, a regular day, food dropped from 104 to 100 and oxygen from 180 to 171. The expected consumption
> is 4 food and 8 oxygen, the actual consumption is 4 and 9. The deviations are `dF = 0`, `dO = +1`, so this is an
> `OXYGEN_LEAK` anomaly.

The anomaly type names (`TEMPERATURE`, `GAP`, `STOWAWAY`, `OXYGEN_LEAK`, `FOOD_LOSS`, `MISMATCH`) are printed exactly
like this. The exact form of all required output lines is described in the [Output Format](#output-format) section.

## Functionality

The program must:

1. Process named program arguments.
2. Check that all required arguments are given and that they have valid values.
3. Load the record file into dynamically allocated arrays with no limit on the number of lines.
4. Detect corrupted lines and remember their numbers.
5. Find anomalies according to the rules above.
6. Process the investigator's commands until the `quit` command or the end of input.
7. Always write the final report to a text file when exiting.
8. Free all allocated memory and close all open files before exiting.
9. Clearly inform the user about invalid arguments, file errors and invalid commands.

## Inputs and Arguments

Arguments may be given in any order. Every argument must be followed by its value.

### Required Arguments

| Argument        | Description                          | Valid values               |
|-----------------|--------------------------------------|----------------------------|
| `--input FILE`  | Path to the black box record file.   | Path to an existing file.  |

### Optional Arguments

| Argument             | Description                                                                                  | Valid values and default                              |
|----------------------|----------------------------------------------------------------------------------------------|-------------------------------------------------------|
| `--report FILE`      | File to which the program writes the final report when it exits. An existing file is overwritten. | Path to a file. Default `report.txt`.                 |
| `--tolerance N`      | The largest consumption deviation that is not yet considered an anomaly.                    | Integer from `0` to `1000`. Default `0`.              |
| `--temp-min X`       | Lower limit of the allowed temperature in °C.                                                | Decimal number from `-100` to `100`. Default `18.0`.  |
| `--temp-max X`       | Upper limit of the allowed temperature in °C.                                                | Decimal number from `-100` to `100`. Default `26.0`.  |

The value of `--temp-min` must be less than the value of `--temp-max`, otherwise it is an argument error.

### Helper Argument

| Argument | Description                                                                                                         |
|----------|---------------------------------------------------------------------------------------------------------------------|
| `--help` | Prints help describing the program, its arguments, the interactive commands and their usage. The help must contain the word `Help`. |

### Example Runs

Show help:

```bash
./bin/blackbox --help
```

Investigating a record (the report is written to `report.txt` on exit):

```bash
./bin/blackbox --input data/vega7_leak.csv
```

Custom report file, tolerance and temperature range:

```bash
./bin/blackbox --input data/vega7_mystery.csv --report mystery_report.txt --tolerance 1 --temp-min 17.5 --temp-max 27
```

## Output Format

The program's output is checked by automated tests that run the program in a terminal and search the screen for
specific lines. Therefore the following rules apply to the output:

- The entire output of the program (help, reports, warnings and errors) is **in English** and contains ASCII
  characters only.
- Lines that the assignment marks as **required** must have **exactly** the given form: the same words, upper and
  lower case, colons and spaces (one space between words). Each required line is a separate line of output.
- Besides the required lines, the program may print other text, such as headings or separators. Such text, however,
  must not be on the same line as a required line.
- No output line may be longer than **80 characters**.
- Error messages start with the word `Error:` and warnings in interactive mode start with the word `Warning:`. They
  are followed by a clear description of the problem in your own words (in English).

In the templates below, values filled in by the program are written in upper case inside angle brackets `<...>`.
Decimal numbers are printed with a dot, the temperature with **one** decimal place, averages with **two** decimal
places. Deviations are always printed with a sign (`+0`, `+3`, `-2`).

## Interactive Mode

When started, the program loads the file and prints the first part of the final report,
i.e. the header and record integrity (see below). Then it repeatedly prints the prompt exactly as `blackbox> ` (with a
space at the end, without a newline) and reads one command from standard input.

| Command               | Required output                                                                                              |
|-----------------------|--------------------------------------------------------------------------------------------------------------|
| `help`                | List of commands. Must contain the word `Help`.                                                              |
| `info`                | The *Header and record integrity* part of the report.                                                        |
| `day <N>`             | The record line for day `N` (template below). If the record does not exist, a warning.                      |
| `range <A> <B>`       | Record lines for all days from `A` to `B` inclusive, in ascending order. If `A > B` or there is no record in the range, a warning. |
| `stats <QUANTITY>`    | A statistics line (template below). The quantity is `food`, `oxygen` or `temperature`.                       |
| `anomalies`           | The *Anomalies* part of the report.                                                                          |
| `verdict`             | The *Investigation verdict* part of the report.                                                              |
| `quit`                | Writes the final report to the file, prints `Report saved: <FILE>` and `Investigation finished` and exits with code `0`. |

Record line template (commands `day` and `range`):

```text
DAY <DAY> crew <CREW> food <FOOD> oxygen <OXYGEN> temperature <TEMPERATURE> <EVENT>
```

Statistics line template (command `stats`):

```text
<QUANTITY> min <MIN> day <MIN_DAY> max <MAX> day <MAX_DAY> average <AVERAGE>
```

Rules:

- Statistics are calculated from all valid records. If the minimum or maximum occurs on several days, the **first**
  such day is printed. For temperature, the minimum and maximum are printed with one decimal place; for food and oxygen
  as integers.
- For an unknown command or an invalid parameter (e.g. `day abc`, `stats pressure`, `range 5`) the program prints a
  warning and continues with the next prompt. An empty line is ignored.
- If the program receives end of input (EOF, `Ctrl+D` in a terminal) while waiting for a command, it behaves the same
  as after the `quit` command.
- If the final report cannot be written on exit (the file cannot be opened for writing), the program prints an error
  and exits with exit code `2`.

### Example of an Interactive Investigation

For the command `./bin/blackbox --input data/vega7_leak.csv` (after the record integrity has been printed):

```text
blackbox> day 15
DAY 15 crew 4 food 100 oxygen 171 temperature 21.3 OK
blackbox> range 8 10
DAY 8 crew 4 food 128 oxygen 236 temperature 21.7 OK
DAY 9 crew 4 food 124 oxygen 220 temperature 21.6 STORM
DAY 10 crew 4 food 120 oxygen 212 temperature 21.4 OK
blackbox> stats temperature
temperature min 16.9 day 26 max 21.7 day 1 average 20.44
blackbox> stats oxygen
oxygen min 6 day 26 max 300 day 0 average 177.19
blackbox> stats pressure
Warning: unknown quantity "pressure", use food, oxygen or temperature
blackbox> day 99
Warning: no record for day 99
blackbox> quit
Report saved: report.txt
Investigation finished
```

## Final Report

When the program exits (the `quit` command or end of input), it always writes the final report to the file given by
the `--report` argument, by default `report.txt`. The report has three parts, which follow one another in this order.
The program can also print each part on the screen with the `info`, `anomalies` and `verdict` commands; the required
lines on the screen and in the file are the same. The required lines within each part also follow the given order.

### 1. Header and Record Integrity

```text
File: <PATH>
Tolerance: <TOLERANCE>
Temperature range: <TEMP_MIN> to <TEMP_MAX>
Record lines: <COUNT>
Valid records: <COUNT>
Corrupted lines: <COUNT>
Corrupted line: <LINE_NUMBER>
Day range: <FIRST_DAY>-<LAST_DAY>
```

- `<PATH>` is the value of the `--input` argument exactly as it was given.
- `Record lines` are all lines except the header and empty lines at the end of the file.
- The `Corrupted line: ...` line is printed separately for **each** corrupted line, in ascending order. If there are no
  corrupted lines, it is not printed at all.

### 2. Anomalies

Each anomaly is on a separate line, in the order of the analysis:

```text
DAY <DAY> TEMPERATURE <TEMPERATURE>
DAY <DAY> GAP <FIRST_MISSING_DAY>-<LAST_MISSING_DAY>
DAY <DAY> <TYPE> food <FOOD_DEVIATION> oxygen <OXYGEN_DEVIATION>
```

where `<TYPE>` is `STOWAWAY`, `OXYGEN_LEAK`, `FOOD_LOSS` or `MISMATCH`. If no anomaly was found, the single line
`No anomalies` is printed.

### 3. Investigation Verdict

```text
Count TEMPERATURE: <COUNT>
Count GAP: <COUNT>
Count STOWAWAY: <COUNT>
Count OXYGEN_LEAK: <COUNT>
Count FOOD_LOSS: <COUNT>
Count MISMATCH: <COUNT>
First supply anomaly: <DAY or NONE>
Main cause: <TYPE or NONE>
Unexplained food loss: <SUM>
Unexplained oxygen loss: <SUM>
Last record: day <DAY> crew <CREW> food <FOOD> oxygen <OXYGEN>
Endurance: <DAYS>
CRITICAL: the crew has no supplies for another day
```

- **First supply anomaly** is the day of the first anomaly of type `STOWAWAY`, `OXYGEN_LEAK`, `FOOD_LOSS` or
  `MISMATCH`. If there is none, `NONE` is printed.
- **Main cause** is the consumption anomaly type with the highest number of occurrences. In case of a tie, the order
  `STOWAWAY`, `OXYGEN_LEAK`, `FOOD_LOSS`, `MISMATCH` decides. If there are no consumption anomalies, `NONE` is printed.
- **Unexplained loss** is the sum of the **positive** deviations of all consumption anomalies, separately for food and
  oxygen.
- **Last record** is the last valid record in the file.
- **Endurance** is the number of whole days the supplies from the last record would last at regular consumption:

```text
endurance = min( food / crew , oxygen / (2 * crew) )      (integer division)
```

- The last line `CRITICAL: ...` is printed **only** when the endurance is `0`.

### Example Output

After running

```bash
./bin/blackbox --input data/vega7_training.csv
```

and entering the `quit` command, the file `report.txt` may look like this (headings and separators are optional):

```text
============ BLACK BOX =============
File: data/vega7_training.csv
Tolerance: 0
Temperature range: 18.0 to 26.0
------------------------------------
RECORD INTEGRITY
Record lines: 11
Valid records: 11
Corrupted lines: 0
Day range: 0-10
------------------------------------
ANOMALIES
No anomalies
------------------------------------
INVESTIGATION VERDICT
Count TEMPERATURE: 0
Count GAP: 0
Count STOWAWAY: 0
Count OXYGEN_LEAK: 0
Count FOOD_LOSS: 0
Count MISMATCH: 0
First supply anomaly: NONE
Main cause: NONE
Unexplained food loss: 0
Unexplained oxygen loss: 0
Last record: day 10 crew 3 food 15 oxygen 24
Endurance: 4
====================================
```

For the file `data/vega7_leak.csv` the report looks like this:

```text
============ BLACK BOX =============
File: data/vega7_leak.csv
Tolerance: 0
Temperature range: 18.0 to 26.0
------------------------------------
RECORD INTEGRITY
Record lines: 27
Valid records: 27
Corrupted lines: 0
Day range: 0-26
------------------------------------
ANOMALIES
DAY 15 OXYGEN_LEAK food +0 oxygen +1
DAY 16 OXYGEN_LEAK food +0 oxygen +2
DAY 17 OXYGEN_LEAK food +0 oxygen +3
DAY 18 OXYGEN_LEAK food +0 oxygen +4
DAY 19 OXYGEN_LEAK food +0 oxygen +5
DAY 20 OXYGEN_LEAK food +0 oxygen +6
DAY 21 OXYGEN_LEAK food +0 oxygen +7
DAY 22 OXYGEN_LEAK food +0 oxygen +8
DAY 23 OXYGEN_LEAK food +0 oxygen +9
DAY 24 TEMPERATURE 17.7
DAY 24 OXYGEN_LEAK food +0 oxygen +10
DAY 25 TEMPERATURE 17.3
DAY 25 OXYGEN_LEAK food +0 oxygen +11
DAY 26 TEMPERATURE 16.9
DAY 26 OXYGEN_LEAK food +0 oxygen +12
------------------------------------
INVESTIGATION VERDICT
Count TEMPERATURE: 3
Count GAP: 0
Count STOWAWAY: 0
Count OXYGEN_LEAK: 12
Count FOOD_LOSS: 0
Count MISMATCH: 0
First supply anomaly: 15
Main cause: OXYGEN_LEAK
Unexplained food loss: 0
Unexplained oxygen loss: 78
Last record: day 26 crew 4 food 56 oxygen 6
Endurance: 0
CRITICAL: the crew has no supplies for another day
====================================
```

## Error States and Validation

The program must print an error message starting with the word `Error:` and exit with exit code **1** if:

- the required `--input` argument is missing or an argument has no value,
- an argument contains a value that is not a number of the required type,
- a numeric value is outside the allowed range,
- `--temp-min` is not less than `--temp-max`,
- the user gave an unknown argument or the same argument more than once.

The program must print an error message starting with the word `Error:` and exit with exit code **2** if:

- the input file does not exist or cannot be opened,
- the first line of the file is not the expected header,
- the file contains no valid record at all,
- memory allocation fails,
- the final report file cannot be opened for writing on exit.

When there is an argument error, the file is not opened at all. If the `--help` argument is given, the program prints
only the help and exits with code **0**, even if other arguments are given. On a successful run the program returns
**0**. Neither corrupted lines nor found anomalies are program errors; they are valid results of the investigation.

## Implementation

Implement the program in **C 17**. It must compile with the standard **GCC** compiler without platform-specific
extensions and without warnings with the `-Wall -Wextra` switches.

### Working with Memory

- Store the valid records in **dynamically allocated arrays** (`malloc`, `realloc`). You do not know the number of
  lines in the file in advance, so the arrays must grow while loading, for example by doubling the capacity when it is
  full.
- Static arrays with a fixed maximum number of records (e.g. `int food[10000]`) are **not allowed**. The tests may use
  a file with hundreds of thousands of records.
- Check the result of every allocation. With `realloc`, do not lose the original pointer if the allocation fails.
- Before the program exits, free all allocated memory with `free`, including when exiting because of an error.

- Structures (`struct`) are covered only in exercise 8, so the assignment does not require them. Store the records in
  **parallel arrays** (one array per column; the same index means the same record). We recommend storing the event as
  an integer, for example `0 = START`, `1 = OK` and so on.
- **Do not use global variables.** Declare the arrays as local variables in the `main` function and pass them to other
  functions as parameters.
- **Hint – changing an array inside a function.** If a function has to grow an array with `realloc`, passing just the
  `int *` pointer is not enough. The function would only change its local copy of the pointer and `main` would never
  learn the new address. Therefore pass the **address of the pointer**, i.e. a parameter of type `int **`:

```c
int grow_int_array(int **array, int new_capacity) {
    int *tmp = realloc(*array, new_capacity * sizeof(int));
    if (tmp == NULL) {
        return 0;          /* the original array in *array stays valid */
    }
    *array = tmp;          /* changes the pointer in main */
    return 1;
}

/* in main: */
int *food = NULL;
int capacity = 0;
if (!grow_int_array(&food, 8)) { /* allocation error */ }
capacity = 8;
food[0] = 45;              /* the array is used as usual */
```

Likewise, if a function changes the number of loaded records or the capacity, it receives their address
(`int *count`, `int *capacity`). Prepare a similar function for `double **` for the temperature array.
- **Hint – anomalies.** You do not have to store the anomalies in additional arrays. It is enough to recompute them by
  going through the records every time they are printed (the `anomalies` and `verdict` commands and writing the
  report).

### Working with Files

- Read the file line by line (e.g. `fgets`) and split each line into values (e.g. `strtok`, `sscanf` or your own
  function). Beware: `strtok` skips empty values between two commas.
- To convert text to a number with error checking, use `strtol` and `strtod` and check the `endptr` pointer.
- Close every opened file with `fclose`.
- Tip: if the function that prints the report takes a parameter of type `FILE *`, you can call it once with `stdout`
  and once with an opened file. The output on the screen and in the file is then guaranteed to be the same.

### Code Structure

Split the program into your own functions. The source code must contain at least **8 of your own functions including
the `main` function**. At least one function must return several results through **pointer parameters** (e.g. the
minimum, maximum and the day of the minimum for the `stats` command). Recommended tasks for separate functions:

- printing the help,
- processing and validating the arguments,
- converting and validating a single number from text,
- processing a single CSV line,
- loading the whole file and growing the arrays,
- calculating the expected consumption and determining the anomaly type,
- calculating statistics (min, max, average),
- processing a single interactive command,
- printing the final report to a `FILE *`,
- freeing memory.

All of the program's source code must be in the file `src/main.c`. Do not change the project template files needed for
compilation and testing unless the assignment or the teacher explicitly says otherwise. Do not change the files in the
`data/` folder; the tests rely on them.

When processing arguments, you may take inspiration from the article
[Práca s argumentami programu v jazyku C](https://zapr.interes.group/guides/program_arguments/) (Working with program
arguments in C) on the course website, or from your own solution of the first project. You may use the functions of
the C standard library.

You may use AI tools during implementation for discussion, finding bugs and testing. **However, it is forbidden to let
AI generate the solution directly or to copy larger parts of the solution from AI or the internet.** The submitted
code must be the result of your own work and knowledge.

### Compilation

Compile the program from the project root folder with the command:

```bash
gcc -std=c17 -o bin/blackbox -Wall -Wextra src/main.c
```

The executable will be in `bin/blackbox`.

## Testing

The functionality of the solution will be verified by automated tests written with the [tui-grade](https://github.com/tuplle/tui-grade) library, which
internally uses the [tui-test](https://github.com/microsoft/tui-test) library. The tests run the program in a terminal
emulator, type commands on the keyboard including `Ctrl+D`, search the screen for the required output lines and check
the program's exit code and the content of the final report file. Besides the attached files, the tests also use other
records that are not published in advance. In addition, the teacher will read the source code and grade the division
into functions, readability and memory management.

The tests will mainly check:

- displaying the help,
- missing, invalid, duplicate and unknown arguments,
- input file errors (non-existent file, wrong header, no valid record),
- detection of corrupted lines and their numbers, files with `\r\n` line endings,
- loading a large file,
- correct anomaly types, days and deviations, including the tolerance and the temperature range,
- the content of the final report, the main cause, the unexplained loss and the endurance,
- interactive commands, invalid commands and end of input,
- the content of the final report file, including with a custom file name,
- the program's exit codes on success and on errors.

The output must be deterministic: with the same arguments, file and commands, the program must print the same result.
After an argument error or an input file error, the program must not wait for input.

> 🕵️ **What happened on Vega-7?** When your program correctly analyses the file `data/vega7_mystery.csv`, its
> investigation verdict will reveal what was really going on aboard. If the result does not make sense, the bug is
> most likely in your code, not in the black box.

## Grading

The assignment is worth **20 points**. A program that does not work or does not compile cannot get points for
functionality.

| Area                                                                  | Points |
|-----------------------------------------------------------------------|-------:|
| Compilation, project structure and executability                      |      2 |
| Argument processing, `--help` and validation                          |      3 |
| Loading the CSV, corrupted lines and dynamic array allocation         |      4 |
| Anomaly analysis and investigation verdict                            |      4 |
| Interactive commands                                                  |      3 |
| Writing the report to a file                                          |      1 |
| Splitting into functions, readability, memory management and error reporting |      3 |
| **Total**                                                             | **20** |

The grading will also take into account:

- correct use of pointers and dynamic memory (no memory leaks, no out-of-bounds access),
- working with files, including error handling,
- working with variables, loops and program control flow,
- correct use of your own functions and their parameters,
- handling of edge cases and invalid input,
- compliance with the specification and the output format.

## Getting the Project Template

The assignment is available as a **GitHub template repository**. At the start, create your own copy using the GitHub
**Use this template** feature, or download the project as a ZIP. The template also contains the `data/` folder with
the black box records.

**Sharing your solution code with classmates is strictly forbidden.** If you create your copy with **Use this
template**, set the repository visibility to **Private**. A public repository with your solution is considered sharing
the code.

**Template repository
link:** [https://github.com/Interes-Group/pevs-zapr-2026-zadanie2](https://github.com/Interes-Group/pevs-zapr-2026-zadanie2)

You may use Git to save your changes as you work, but you submit a ZIP archive of the project as described in the next
section.

## Submission

Submit **the whole project as a ZIP archive**, not just the `main.c` file. Submission takes place through the
assignment (*Assignment*) in Microsoft Teams.

1. Check that the project contains all the required files from the template, in particular `src/main.c`, the `data/`
   folder and the files needed for compilation.
2. Pack the whole project folder into a ZIP archive. Recommended name:

   ```text
   surname_name_login_zapr2.zip
   ```

3. Sign in to Microsoft Teams with your **school account** and open the assignment in the course team.
4. In your work section, choose **+ Add work** and attach the ZIP archive.
5. Press **Turn in** and check that the status of the assignment has changed to turned in.

Submission is individual: each student attaches their own ZIP through their own account. Do not upload the file to a
shared channel or to the team's Files tab. Submitting only the source file is not considered a completed assignment.

**Deadline:** `31.12.2026 23:59`

If you have questions or technical problems, contact the teacher through the course communication channels.