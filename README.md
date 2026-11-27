# Student Record Management System in C

A menu-driven console application written in C that manages student records using a **singly linked list**. You can add, delete, modify, display, sort, reverse and save student records. The project is split into multiple modules and built with a Makefile.

## Features

- **Add** a new student record (roll number is assigned automatically)
- **Delete** a record by roll number or by name
- **Modify** a record, searching by roll number, name or percentage
- **Show** all student records
- **Save** records to a file (`student.dat`)
- **Sort** the list by name or by percentage
- **Reverse** the linked list
- **Delete all** records at once
- Input validation for name and percentage (0 to 100)

## Concepts Used

- Singly linked list
- Dynamic memory allocation (`malloc`, `free`)
- Pointer to pointer (`SLL **`)
- File handling (`fopen`, `fprintf`, `fscanf`)
- Multi-file project with a header file
- Makefile for building

## Project Structure

```
mini_proj/
├── stud_main.c    # main function and menu
├── stud_add.c     # add a new record
├── stud_del.c     # delete a record
├── stud_mod.c     # modify a record
├── stud_show.c    # display all records
├── stud_save.c    # save, load, sort, reverse, delete all
├── student.h      # structure definition and function declarations
├── makefile       # build instructions
└── README.md
```

## Data Structure

```c
typedef struct student
{
    int rollno;
    char name[50];
    float percentage;
    struct student *next;
} SLL;
```

## Menu Options

| Key   | Operation              |
|-------|------------------------|
| a / A | Add new record         |
| d / D | Delete a record        |
| s / S | Show the list          |
| m / M | Modify a record        |
| v / V | Save records           |
| t / T | Sort the list          |
| l / L | Delete all the records |
| r / R | Reverse the list       |
| e / E | Exit                   |

## How to Build and Run

### Requirements

- GCC compiler
- Make
- Linux, macOS, or Windows with WSL

### Steps

```bash
git clone <your-repository-link>
cd mini_proj
make
./student
```

To remove the compiled files:

```bash
make clean
```

## Sample Output

```
enter your choice
a/A : Add new record
d/D : Delete a record
s/S : Show the list
m/M : Modify a record
v/V : Save records
e/E : Exit
t/T : Sort the list
l/L : Delete all the records
r/R : Reverse the list
```

## Future Improvements

- Load saved records automatically when the program starts
- Add search by name or roll number as a separate option
- Add more validation for user input

## Author

**Thanuja**
