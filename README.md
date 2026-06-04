# libft

A custom C library that reimplements a set of standard libc functions, along with additional utility functions used throughout the 42 curriculum. This library grows with you — you'll reuse and expand it in almost every project.

---

## Contents

### Part 1 — Libc Functions

Reimplementations of standard C library functions (prefixed with `ft_`):

| Function | Description |
|---|---|
| `ft_isalpha` | Check if character is alphabetic |
| `ft_isdigit` | Check if character is a digit |
| `ft_isalnum` | Check if character is alphanumeric |
| `ft_isascii` | Check if character is in ASCII range |
| `ft_isprint` | Check if character is printable |
| `ft_strlen` | Compute the length of a string |
| `ft_memset` | Fill memory with a byte value |
| `ft_bzero` | Zero out a memory area |
| `ft_memcpy` | Copy memory area |
| `ft_memmove` | Copy memory area (handles overlap) |
| `ft_strlcpy` | Size-bounded string copy |
| `ft_strlcat` | Size-bounded string concatenation |
| `ft_toupper` | Convert character to uppercase |
| `ft_tolower` | Convert character to lowercase |
| `ft_strchr` | Locate first occurrence of character in string |
| `ft_strrchr` | Locate last occurrence of character in string |
| `ft_strncmp` | Compare two strings up to n characters |
| `ft_memchr` | Scan memory for a byte |
| `ft_memcmp` | Compare memory areas |
| `ft_strnstr` | Locate a substring in a string (length-limited) |
| `ft_atoi` | Convert string to integer |
| `ft_calloc` | Allocate and zero-initialize memory |
| `ft_strdup` | Duplicate a string |

---

### Part 2 — Additional Functions

Extra utility functions not in libc (or with different behavior):

| Function | Description |
|---|---|
| `ft_substr` | Extract a substring from a string |
| `ft_strjoin` | Concatenate two strings into a new one |
| `ft_strtrim` | Trim leading and trailing characters from a set |
| `ft_split` | Split a string by a delimiter into an array |
| `ft_itoa` | Convert integer to string |
| `ft_strmapi` | Apply a function to each character of a string (new string) |
| `ft_striteri` | Apply a function to each character of a string (in place) |
| `ft_putchar_fd` | Output a character to a file descriptor |
| `ft_putstr_fd` | Output a string to a file descriptor |
| `ft_putendl_fd` | Output a string followed by a newline to a file descriptor |
| `ft_putnbr_fd` | Output an integer to a file descriptor |

---

### Bonus — Linked List Functions

| Function | Description |
|---|---|
| `ft_lstnew` | Create a new list node |
| `ft_lstadd_front` | Add a node at the front of the list |
| `ft_lstsize` | Count the number of nodes in a list |
| `ft_lstlast` | Return the last node of the list |
| `ft_lstadd_back` | Add a node at the back of the list |
| `ft_lstdelone` | Delete a single node (using a custom del function) |
| `ft_lstclear` | Delete and free all nodes in the list |
| `ft_lstiter` | Apply a function to each node's content |
| `ft_lstmap` | Apply a function to each node, creating a new list |

---

## Getting Started

### Prerequisites

- GCC or Clang
- GNU Make


This produces `libft.a` — the static library.

### Build with Bonus

```bash
make bonus
```

### Other Makefile Rules

```bash
make clean    # Remove object files
make fclean   # Remove object files and libft.a
make re       # fclean + all
```

---

## Usage

Include the header and link the library when compiling your project:

```bash
gcc main.c -L. -lft -I. -o my_program
```

In your source files:

```c
#include "libft.h"

int main(void)
{
    char    *str;
    char    **split;

    str = ft_strjoin("Hello, ", "world!");
    ft_putendl_fd(str, 1);

    split = ft_split("one:two:three", ':');
    ft_putstr_fd(split[0], 1);

    return (0);
}
```

---

## Project Structure

```
libft/
    - Makefile
    - libft.h
    - ft_isalpha.c
    - ft_isdigit.c
    - ft_isalnum.c
    - ft_isascii.c
    - ft_isprint.c
    - ft_strlen.c
    - ft_memset.c
    - ft_bzero.c
    - ft_memcpy.c
    - ft_memmove.c
    - ft_strlcpy.c
    - ft_strlcat.c
    - ft_toupper.c
    - ft_tolower.c
    - ft_strchr.c
    - ft_strrchr.c
    - ft_strncmp.c
    - ft_memchr.c
    - ft_memcmp.c
    - ft_strnstr.c
    - ft_atoi.c
    - ft_calloc.c
    - ft_strdup.c
    - ft_substr.c
    - ft_strjoin.c
    - ft_strtrim.c
    - ft_split.c
    - ft_itoa.c
    - ft_strmapi.c
    - ft_striteri.c
    - ft_putchar_fd.c
    - ft_putstr_fd.c
    - ft_putendl_fd.c
    - ft_putnbr_fd.c
    - ft_lstnew.c
    - ft_lstadd_front.c
    - ft_lstsize.c
    - ft_lstlast.c
    - ft_lstadd_back.c
    - ft_lstdelone.c
    - ft_lstclear.c
    - ft_lstiter.c
    - ft_lstmap.c - 

---

## Implementation Notes

- All functions are written in **C** and comply with the **42 Norm**
- No use of standard library functions unless explicitly allowed by the subject
- No global variables
- All heap-allocated memory is properly freed — no leaks
- Each function is in its own `.c` file
- The `t_list` linked list struct is defined in `libft.h`:

```c
typedef struct s_list
{
    void            *content;
    struct s_list   *next;
}   t_list;
```

---

## Resources

- [42 libft subject (PDF)](https://cdn.intra.42.fr/pdf/pdf/96110/en.subject.pdf)
- [The C Programming Language — K&R](https://en.wikipedia.org/wiki/The_C_Programming_Language)
- `man 3 string`, `man 3 stdlib`, `man 3 mem`

---

## Author

Made by **[asmae]** — 42 Network
