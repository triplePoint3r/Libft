# Libft

**My Own C Standard Library**

Libft is a custom C library 
The first project to be developed as part of the 42 School curriculum. The goal of this project is to recreate a collection of standard C library functions, along with additional utility functions, to gain a deeper understanding of memory management, pointers, strings, and low-level programming.

The library provides reusable functions that can be integrated into future C projects, reducing dependencies on external libraries and strengthening fundamental programming skills.

## Features

Libft currently includes the following function categories:

| Category | Description |
|---|---|
| Character | Character classification and conversion |
| Memory | Memory manipulation and comparison |
| String | String handling and manipulation |
| Conversion | Numeric and string conversions |
| Allocation | Dynamic memory allocation |
| File Descriptor | Output functions using file descriptors |
| Iteration | String iteration and transformation |

## Function Reference

### Character Functions
- `ft_isalpha`
- `ft_isdigit`
- `ft_isalnum`
- `ft_isascii`
- `ft_isprint`
- `ft_tolower`
- `ft_toupper`

### Memory Functions
- `ft_memset`
- `ft_bzero`
- `ft_memcpy`
- `ft_memmove`
- `ft_memchr`
- `ft_memcmp`

### String Functions
- `ft_strlen`
- `ft_strchr`
- `ft_strrchr`
- `ft_strncmp`
- `ft_strnstr`
- `ft_strdup`
- `ft_strlcpy`
- `ft_strlcat`

### Conversion Functions
- `ft_atoi`
- `ft_itoa`

### Memory Allocation
- `ft_calloc`

### String Manipulation
- `ft_substr`
- `ft_strjoin`
- `ft_strtrim`
- `ft_split`
- `ft_strmapi`
- `ft_striteri`

### File Descriptor Functions
- `ft_putchar_fd`
- `ft_putstr_fd`
- `ft_putendl_fd`
- `ft_putnbr_fd`


## Compilation

Clone the repository:

```bash
git clone <repository-url>
cd libft
```

Compile the library:

```bash
make
```

This generates the static library:

```text
libft.a
```

### Makefile Commands

| Command | Description |
|---|---|
| `make` | Compile the library |
| `make clean` | Remove object files |
| `make fclean` | Remove object files and the library |
| `make re` | Rebuild the library |

## Usage

Include `libft.h` in your C source files:

```c
#include "libft.h"
```

Compile your project with the library:

```bash
cc main.c -L. -lft -I. -o program
```

## Compilation Standards

The project follows strict compilation flags:

```bash
-Wall -Wextra -Werror
```
---
# Referance

[man 7](https://man7.org/index.html)


*Built from scratch in C.*