*This project has been created as part of the 42 curriculum by alcacere.*

<div align="center">

# get_next_line

**Read a file descriptor one line at a time, with any buffer size and many open files at once.**

![42 Madrid](https://img.shields.io/badge/42-Madrid-000000?style=flat-square&logo=42&logoColor=white)
![Language](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Norminette](https://img.shields.io/badge/norminette-passing-2ea44f?style=flat-square)

</div>

---

## Description

```c
char *get_next_line(int fd);
```

Each call returns the next line read from `fd`, including the trailing `\n` when there is one. It returns `NULL` when there is nothing left to read or an error occurs. The caller frees each line.

The project is about **static variables** and **buffer management**: `read()` returns arbitrary chunks of `BUFFER_SIZE` bytes, and whatever comes after a newline has to be kept until the next call.

### How it works

- **One state per file descriptor.** A `static t_gnl_state stc[1024]` array stores a separate buffer for every fd, so you can alternate between several files and each one keeps its place (the bonus part).
- **Growable buffer.** Each state keeps a `buffer`, its `len` and its `capacity`. When new data does not fit, the capacity doubles, so there is no repeated `strjoin` and no quadratic copying on long lines.
- **Length-aware search.** The newline search works on `len` rather than on `\0`, and the leftover bytes after a line are moved to the front of the buffer for the next call.
- **Clean shutdown.** At end of file or on an error, the buffer for that fd is freed and its state is reset.

## Instructions

This version uses my [libft](https://github.com/alcacere/libft) (`ft_memcpy`), and libft already includes `get_next_line`. To build it on its own:

```bash
git clone https://github.com/alcacere/get_next_line.git
git clone https://github.com/alcacere/libft.git
make -C libft
```

```c
#include <fcntl.h>
#include <stdio.h>
#include "get_next_line.h"

int main(void)
{
    int   fd = open("file.txt", O_RDONLY);
    char *line;

    while ((line = get_next_line(fd)))
    {
        printf("%s", line);
        free(line);
    }
    close(fd);
    return (0);
}
```

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line/get_next_line.c \
   -I get_next_line -I libft/include -L libft -lft
```

`BUFFER_SIZE` defaults to `128` and can be set to any positive value at compile time.

## Resources

- `man 2 read`
- [Static variables in C — GeeksforGeeks](https://www.geeksforgeeks.org/static-variables-in-c/)

**Use of AI:** this README was drafted with AI assistance from the repository's code and reviewed by the author. All code was written by the author.
