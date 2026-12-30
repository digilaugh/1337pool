# 1337 Pool · C Piscine

**My solutions to the 1337 (42) C piscine.** Eight C modules, two shell modules, 64 exercises, written in the 42 Norm.

![Language](https://img.shields.io/badge/language-C-00599C?logo=c&logoColor=white)
![Shell](https://img.shields.io/badge/shell-bash-4EAA25?logo=gnu-bash&logoColor=white)
![School](https://img.shields.io/badge/1337-42%20Network-black)
![Exercises](https://img.shields.io/badge/exercises-64-blue)

## About

The piscine ("pool") is the four week selection bootcamp at [1337](https://1337.ma), the 42 network school in Morocco. There are no lectures: you learn C, the shell and Unix by writing code every day and getting evaluated by your peers at the end of each week.

This repository is the work I produced during that month. The C modules `c00` to `c07` cover the language from a single `write` call up to dynamic allocation, and `shell00` and `shell01` cover the shell, git and Unix permissions.

Every exercise is self contained, carries the standard 42 header and is written in the 42 Norm style: tab indentation, no `for` loops, no `printf`, functions under 25 lines, one function per file when the subject asks for it.

## Modules

| Module | Theme | Exercises | Highlights |
| :--- | :--- | :---: | :--- |
| [`c00`](c00) | Writing to a file descriptor | 7 | `ft_putchar`, `ft_print_comb` |
| [`c01`](c01) | Pointers and arithmetic | 7 | `ft_ultimate_ft`, `ft_ultimate_div_mod` |
| [`c02`](c02) | String manipulation | 10 | `ft_strcapitalize`, `ft_str_is_printable` |
| [`c03`](c03) | Comparing and joining strings | 5 | `ft_strcmp`, `ft_strstr` |
| [`c04`](c04) | Numbers and strings | 4 | `ft_putnbr`, `ft_atoi` |
| [`c05`](c05) | Recursion and math | 8 | `ft_fibonacci`, `ft_find_next_prime` |
| [`c06`](c06) | Program arguments | 3 | `ft_print_params`, `ft_rev_params` |
| [`c07`](c07) | Dynamic allocation | 4 | `ft_strdup`, `ft_strjoin` |
| [`shell00`](shell00) | Shell basics, git, file types | 10 | `git_commit.sh`, `ft_magic` |
| [`shell01`](shell01) | Filters, permissions, environment | 6 | `print_groups.sh`, `find_sh.sh` |

## Layout

```
.
├── c00 … c07        C modules, one directory per exercise (ex00, ex01, …)
└── shell00, shell01 Shell modules, one directory per exercise
```

Each exercise directory holds the single file the subject asks for, for example:

```
c02/ex09/ft_strcapitalize.c
shell00/ex05/git_commit.sh
```

## Build and run

The submitted files contain no `main`, as the subjects require, so each exercise is compiled together with your own test file:

```sh
gcc -Wall -Wextra -Werror c00/ex00/ft_putchar.c main.c -o test
./test
```

Shell exercises run directly:

```sh
sh shell00/ex05/git_commit.sh     # last 5 commit hashes
sh shell01/ex03/count_files.sh    # count files and directories
```

## The 42 Norm

The Norm is 42's coding standard. The rules that shape most of this code:

- Tabs for indentation, one instruction per line
- Functions of 25 lines or fewer, 4 parameters at most
- No `for`, `do while`, `switch` or ternary operators
- No global variables, one variable per declaration
- Every file starts with the standard 42 header
- No standard output functions in the submitted code, only `write`

## Author

**Ilyas El Qarfi** · [@digilaugh](https://github.com/digilaugh)

Written during the 1337 piscine, July to September 2024.
