# GSM Subscriber Management System

An individual assignment developed for a second-year university C programming course.

The project uses a console-based subscriber management scenario to practice structured programming, structs, arrays, string handling, searching, and sorting. It is preserved as an academic project showing my work at that stage of learning C.

## Features

- Add, search, update, and delete subscriber records.
- Search by name, surname, or identification number.
- Report operator changes for a selected year.
- Count subscribers considered loyal to each operator using the program's comparison rules.
- Rank campaigns by subscriber count using bubble sort.

The console interface and original source comments are in Turkish.

## C concepts practiced

| Concept | Use in the assignment |
| --- | --- |
| Structs and nested structs | Subscriber records and dates |
| Fixed-size arrays | Subscriber storage and campaign counts |
| Functions and control flow | Menu dispatch and separate operations |
| Strings and pointers | Field comparisons, input, and updates |
| Linear search | Finding subscribers and matching campaign names |
| Array shifting | Closing the gap after a record is deleted |
| Bubble sort | Sorting campaign counts in descending order |

## Repository structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── src/
    ├── main.c          # Menu, subscriber operations, and reports
    └── veri_seti.h     # Record types and initial subscriber data
```

The submitted C source is stored as `src/main.c`; the original header name is retained so its include remains valid. Source contents are preserved. Only file locations, names, and repository documentation have been organized.

## Build and run

Install GCC and make sure `gcc` is available in your terminal. Run the commands below from the repository root after downloading or cloning it.

### Windows — PowerShell with MinGW-w64

```powershell
New-Item -ItemType Directory -Force build | Out-Null
gcc -std=c11 -Wall -Wextra -Wpedantic src/main.c -o build/gsm-subscriber-system.exe
.\build\gsm-subscriber-system.exe
```

### Linux / macOS — shell with GCC

```sh
mkdir -p build
gcc -std=c11 -Wall -Wextra -Wpedantic src/main.c -o build/gsm-subscriber-system
./build/gsm-subscriber-system
```

The program requests the `turkish` locale. Availability and Turkish character display depend on the operating system, terminal, and compiler configuration.

## Usage

The program starts with 100 records from the bundled header. Select an operation from the menu:

| Option | Operation |
| --- | --- |
| `1` | Add a subscriber |
| `2` | Delete a subscriber |
| `3` | Update subscriber details |
| `4` | Search subscribers |
| `5` | Report operator changes for a year |
| `6` | Show operator loyalty counts |
| `7` | Show campaign popularity |
| `0` | Exit |

For a first run, choose `6` or `7` to view a report, then `0` to exit. Subscriber operations ask for additional fields.

## Scope and limitations

- Data is held in memory. Changes are lost when the program exits; there is no database or file persistence.
- The subscriber array has a fixed capacity of 1,000 records. Campaign reporting uses a separate fixed-size array.
- Input handling reflects the original coursework. Some string reads are unbounded and input conversion checks are incomplete; invalid input needs further review.

## Verification

Verified on Windows with MinGW-w64 GCC 16.1.0:

- Compilation with `-std=c11 -Wall -Wextra -Wpedantic` succeeded.
- Opening the menu and exiting with `0` succeeded.
- An invalid numeric menu choice returned to the menu.
- Operator loyalty and campaign popularity reports completed, followed by a normal exit.

The compiler reported signed/unsigned comparison warnings in loops using `strlen`. These original warnings remain for future review. Add, edit, delete, and search flows have not been comprehensively tested in this repository cleanup. The Linux/macOS commands have not been tested here.

## License

[MIT](LICENSE).
