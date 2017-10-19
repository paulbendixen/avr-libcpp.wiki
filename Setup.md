This page should describe how to get the library into the compiler

# Motivation
This library was concepted by the fact that if you run the following:
    `avr-gcc -print-prog-name=cc1plus` -v
you should see something like:

        ignoring nonexistent directory "/usr/lib/gcc/avr/4.9.2/../../../avr/include/c++/4.9.2"

This makes me think that the directory /usr/lib/avr/include/c++/4.9.2 would be a good place to put a replacement library.
So the way to use this is to clone the repository and then link it in.
I'm using:

        ln -s /usr/lib/avr/include/c++/4.9.2 [Path to repo]/lib

after creating the c++ directory