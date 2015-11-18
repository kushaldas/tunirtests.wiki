This document explains how to write a new test case. As you may already have noticed, the tests are actually simple [Python Unittests](https://docs.python.org/3/library/unittest.html). As from Fedora 23 our Cloud Base and Atomic images have only Python 3, we write our testcases in Python 3 only.

## How they work?

While we do manual testing of some project, we generally run some command, and check the output, or exit code to verify if the command did what it was supposed to do. We do the same but using Python unittests. If you see any of the testcases' Python source code, you will find that we import two functions

`from .testutils import system, if_atomic`

The system function can execute a terminal command, it returns the output, any error message, and the exit code of the command given. We use *if_atomic* to function to skip or run tests particularly for an Atomic image.