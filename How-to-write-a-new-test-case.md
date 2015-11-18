This document explains how to write a new test case. As you may already have noticed, the tests are actually simple [Python Unittests](https://docs.python.org/3/library/unittest.html). As from Fedora 23 our Cloud Base and Atomic images have only Python 3, we write our testcases in Python 3 only.

## How they work?

While we do manual testing of some project, we generally run some command, and check the output, or exit code to verify if the command did what it was supposed to do. We do the same but using Python unittests. If you see any of the testcases' Python source code, you will find that we import two functions

`from .testutils import system, if_atomic`

The system function can execute a terminal command, it returns the output, any error message, and the exit code of the command given. We use *if_atomic* to function to skip or run tests particularly for an Atomic image.

## Anatomy of a test case

Say we have to check if *docker* rpm is installed in the Atomic image. We can do it manually using rpm command in the following way.

`rpm -q docker`

If the docker package is not installed, it will say that in the output of the command.

`package docker is not installed`

So let us convert this into a Python test case.

    @unittest.skipUnless(if_atomic(), "It's not an Atomic image")
    class TestDockerInstalled(unittest.TestCase):
    
        def test_run(self):
            out, err, eid = system('rpm -q docker')
            out = out.decode('utf-8')
            self.assertFalse('not installed' in out, out)`


As you can see, we are converting back the out to a string from bytes using decode method. There are many such test example in the atomictests or nongatingtests file. If you need any help, feel free to ping trishna_g, fhackdroid or kushal on #fedora-cloud channel.