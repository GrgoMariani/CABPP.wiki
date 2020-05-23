Welcome to the CABPP wiki!

## What is CABPP?
C++ Automata Based Programming Paradigm

## So what is it?
It is a minimal framework that you can use to develop your applications. Maybe you can check one [similar project](https://github.com/GrgoMariani/Python-Automata-Based-Programming-Paradigm) which could give you a general idea of how these Automatas should work.

## How do I build it?
There is a Makefile which you can use to develop your own Automatas in dynamic library form. All you need to do to build the example is `make all` and run `./build/framework.exe`

## How do I develop my own Automatas with it?
Include the header `#include "common/SharedFunctions.h"` and use `STATE()` macro on functions you wish to use as your automata states. Draw the graph of your behaviour using __yEd__.