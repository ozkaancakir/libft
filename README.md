<p align="center">
  <img src=".github/banner.png" alt="libft: 43 C functions, written from scratch" width="100%">
</p>

# libft

A small C library with my own versions of common libc functions, a set of string and output helpers, and a singly linked list. It is the first project of the 42 curriculum, and the later projects build on the same functions.

- **43 functions**, one per file
- **Only `malloc`, `free` and `write`** from the system, nothing else
- Builds to a static library, `libft.a`

## Functions

### Characters

| Function | What it does |
| --- | --- |
| `ft_isalpha`, `ft_isdigit`, `ft_isalnum` | Check for a letter, a digit, or either |
| `ft_isascii`, `ft_isprint` | Check for an ASCII or a printable character |
| `ft_toupper`, `ft_tolower` | Change the case of a letter |

### Memory

| Function | What it does |
| --- | --- |
| `ft_memset`, `ft_bzero` | Fill a block with one byte value, or with zeros |
| `ft_memcpy`, `ft_memmove` | Copy a block; `ft_memmove` allows overlapping blocks |
| `ft_memchr`, `ft_memcmp` | Search in a block, compare two blocks |
| `ft_calloc` | Allocate memory filled with zeros |

### Strings

| Function | What it does |
| --- | --- |
| `ft_strlen` | Length of a string |
| `ft_strlcpy`, `ft_strlcat` | Copy or append with a size limit |
| `ft_strchr`, `ft_strrchr`, `ft_strnstr` | Find a character from the left, from the right, or find a string |
| `ft_strncmp` | Compare up to `n` characters |
| `ft_strdup`, `ft_substr`, `ft_strjoin` | Copy a string, take a part of it, or join two |
| `ft_strtrim` | Remove a set of characters from both ends |
| `ft_split` | Split a string at a separator into a `NULL`-terminated array |
| `ft_strmapi`, `ft_striteri` | Call a function for each character, into a new string or in place |
| `ft_atoi`, `ft_itoa` | Convert between text and `int` |

### Output to a file descriptor

| Function | What it does |
| --- | --- |
| `ft_putchar_fd`, `ft_putstr_fd` | Write a character or a string |
| `ft_putendl_fd` | Write a string and a newline |
| `ft_putnbr_fd` | Write an `int` |

### Linked list

Built with `make bonus`. The type is `t_list`, with a `content` pointer and a `next` pointer.

| Function | What it does |
| --- | --- |
| `ft_lstnew` | Create a node |
| `ft_lstadd_front`, `ft_lstadd_back` | Add a node at the start or at the end |
| `ft_lstsize`, `ft_lstlast` | Count the nodes, find the last one |
| `ft_lstiter`, `ft_lstmap` | Call a function for each node, or build a new list from the results |
| `ft_lstdelone`, `ft_lstclear` | Free one node, or the whole list |

## Build

```sh
git clone https://github.com/ozkaancakir/libft.git
cd libft/libft
make         # libft.a with the main functions
make bonus   # adds the linked list
```

<!-- KNOWN-ISSUE -->
> [!NOTE]
> The build currently stops at `ft_putstr_fd.c` and `ft_putendl_fd.c`: both take a `const char *`, while `libft.h` declares a `char *`.

`make clean` removes the object files, `make fclean` also removes the library, and `make re` builds everything again.

## Use

```c
#include "libft.h"

int	main(void)
{
	char	**words;
	int		i;

	words = ft_split("one two three", ' ');
	if (!words)
		return (1);
	i = 0;
	while (words[i])
	{
		ft_putendl_fd(words[i], 1);
		free(words[i++]);
	}
	free(words);
	return (0);
}
```

```sh
cc main.c -L. -lft -o demo && ./demo
```

```text
one
two
three
```

## My other 42 projects

[ft_printf](https://github.com/ozkaancakir/printf) · [get_next_line](https://github.com/ozkaancakir/get_next_line) · [Piscine](https://github.com/ozkaancakir/42_piscine)
