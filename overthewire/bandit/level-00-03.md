# Bandit levels 0 to 3: SSH and special file names

## Level 0 → 1: reading a file

**Goal:** find the password stored in `readme`, in the home directory.

    ssh bandit0@bandit.labs.overthewire.org -p 2220
    cat ./readme

I knew the file name and location, so I read it directly with `cat`.

## Level 1 → 2: a file named `-`

**Goal:** read a file called `-`.

    cat ./-

For `cat`, a single `-` means "read from the keyboard". Writing `./-` tells it that this is a file in the current directory.

## Level 2 → 3: spaces and dashes in a file name

**Goal:** read a file called `--spaces in this filename--`.

    cat "./--spaces in this filename--"

The quotes keep the spaces inside one single name. The `./` stops the leading `--` from being read as an option.

## What I learned

- Connecting to a server with SSH on a specific port.
- Reading files with `cat`.
- Handling unusual file names with `./` and quotes.
