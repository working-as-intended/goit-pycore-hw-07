# Assistant Bot — Address Book

Homework #10: Extended Object-Oriented Programming in Python  
Neoversity — AI Product Management, MSc in Computer Science

## Overview

A command-line assistant bot for managing contacts, multiple phone numbers,
and birthdays. It extends the address book and CLI assistant developed in
previous homework assignments using object-oriented programming, decorators,
and Python's standard library.

## Getting started

The project was developed using Python 3.14.8. No external dependencies are
required.

Clone the repository and run the bot from the project directory:

```bash
git clone https://github.com/working-as-intended/goit-pycore-hw-07.git
cd goit-pycore-hw-07
python3 main.py
```

## Supported commands

| Command | Description |
| --- | --- |
| `hello` | Display a greeting. |
| `add [name] [phone]` | Create a contact or add a phone to an existing contact. |
| `change [name] [old phone] [new phone]` | Replace the specified phone number. |
| `phone [name]` | Display all phone numbers for a contact. |
| `all` | Display all contacts, phone numbers, and birthdays. |
| `add-birthday [name] [DD.MM.YYYY]` | Set or update a contact's birthday. |
| `show-birthday [name]` | Display a contact's birthday. |
| `birthdays` | Display upcoming birthday greetings. |
| `close` or `exit` | Exit the bot. |

Command names are case-insensitive. Extra whitespace between arguments is
ignored. Commands require the specified number of arguments; invalid input
produces an error or a usage message without terminating the session.
The bot also exits gracefully on EOF or Ctrl+C while waiting for input.

### Example session

```text
Welcome to the assistant bot!
Enter a command: add John 0501234567
Contact added.
Enter a command: add John 0987654321
Contact updated.
Enter a command: change John 0501234567 0671234567
Contact updated.
Enter a command: phone john
0671234567; 0987654321
Enter a command: add-birthday John 15.06.1995
Birthday added.
Enter a command: show-birthday John
15.06.1995
Enter a command: all
Contact name: John, phones: 0671234567; 0987654321, birthday: 15.06.1995
Enter a command: add Alice 123
Phone number must contain exactly 10 digits.
Enter a command: exit
Good bye!
```

## Project structure

```text
goit-pycore-hw-07/
├── address_book.py
├── main.py
├── tests/
│   ├── test_address_book.py
│   └── test_main.py
├── .gitignore
└── README.md
```

- `address_book.py`: contact fields, records, validation, address book,
  and birthday calculation.
- `main.py`: input parsing, command handlers, error handling, and the CLI loop.
- `tests/`: unit and CLI integration tests.

## Design decisions

### Object-oriented model

- `Field` provides common value storage and string representation.
- `Name`, `Phone`, and `Birthday` inherit from `Field` and validate their
  respective values.
- `Record` combines a name, a list of phone numbers, and one optional birthday.
- `AddressBook` inherits from `UserDict` and manages records by name.

The CLI delegates validation and contact operations to the model rather than
reimplementing them. The `input_error` decorator uses `functools.wraps` and
converts expected `ValueError` and `KeyError` exceptions into user-friendly
messages.

### Validation and data integrity

Phone numbers are stored as strings to preserve leading zeros and must contain
exactly ten decimal digits. Birthdays are stored as `datetime` objects and
require the exact `DD.MM.YYYY` format, a valid calendar date, and a date no
later than today. A contact can have only one birthday; a valid new date
replaces the existing one.

New contacts are added to the address book only after phone validation succeeds.
Failed phone or birthday updates preserve the original data. This avoids
partially created contacts and accidental loss of existing information.

### Upcoming birthday greetings

`AddressBook.get_upcoming_birthdays()` returns dictionaries containing `name`
and `congratulation_date` (formatted as `DD.MM.YYYY`). The CLI converts them
into a readable list. The following rules define the calculation:

- The regular search window covers today and the next six calendar days.
- Saturday and Sunday birthdays are moved to the following Monday.
- Birthdays up to two days before today are also considered if their shifted
  greeting date has not passed. This prevents missing weekend greetings on
  Monday.
- A greeting may fall outside the seven-day window if its birthday falls
  within the window and is shifted to Monday.
- February 29 birthdays are treated as February 28 in non-leap years, then
  the weekend rule is applied. The original stored birthday is not changed.
- Contacts without birthdays are skipped. Results are sorted by greeting
  date, then by name.

The algorithm considers the calendar years covered by the search window,
including transitions between December and January. An optional `today`
parameter allows reproducible tests without changing normal CLI behavior.
The method does not modify contact records or track whether a greeting has
actually been sent.

### Algorithmic complexity

Let `n` be the number of contacts, `p` the number of phones in one contact,
`P` the total number of phones, and `k` the number of upcoming greetings.

| Operation | Time complexity |
| --- | --- |
| Find or add a contact | O(1) on average |
| Add a phone to an existing contact | O(1) amortized |
| Find, edit, remove, or display a contact's phones | O(p) |
| Set or update a birthday | O(1) |
| Display all contacts | O(n + P) |
| Find and sort upcoming birthday greetings | O(n + k log k) |

The birthday calculation visits each contact once, checks at most two calendar
years, and sorts only matching greetings. It uses O(k) additional space.
Complexities assume bounded field lengths and average dictionary operations.

## Testing

Run all tests from the project root:

```bash
python3 -m unittest discover -s tests -v
```

The suite contains 56 automated tests:

| Test file | Tests | Coverage |
| --- | ---: | --- |
| `tests/test_address_book.py` | 33 | Fields, records, validation, calendar rules, and data integrity |
| `tests/test_main.py` | 23 | Command handlers, input errors, routing, and CLI integration |
| **Total** | **56** | |

Expected final output:

```text
Ran 56 tests

OK
```

The elapsed time will vary. The tests include valid and invalid input,
seven-day boundary values, leap years, year transitions, weekend greetings,
failed updates, and graceful termination. Fixed dates make calendar tests
reproducible; a separate test exercises the real current-date path. CLI
integration tests launch the program in a subprocess and verify its output,
exit status, and error stream.

## Known limitations

- Contacts are stored in memory only and are lost when the program exits.
- Names are single tokens. The CLI uses `capitalize()` for case-insensitive
  lookup, which may change the original capitalization of a name. Direct
  `AddressBook` lookups are case-sensitive.
- Duplicate phone numbers within a contact are allowed. Editing or removing
  a repeated number affects its first matching occurrence.
- Phone validation accepts Unicode decimal digits; international numbers,
  punctuation, and spaces are not supported.
- Direct use of `AddressBook.add_record()` can replace an existing record
  with the same name. The CLI checks for an existing record before adding one.
- Calendar-based tests that use the real current date may be sensitive to a
  date change during execution around midnight.

These limitations keep the solution focused on the assignment's requirements.
