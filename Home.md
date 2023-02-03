# Sophia 0.3

Sophia is a high-level general-purpose procedural programming language oriented around the actor model. The language arose from the need for a consistent and extensible programming framework, as well as a desire to implement the actor model in a procedural paradigm. It is suitable for a large domain of applications, for beginner users who want to quickly write useful programs as well as experienced users who want to make use of the powerful capabilities of concurrency.

## Principles

### Transparency

Sophia is born out of a dissatisfaction with magic methods, opaque data structures, and forced paradigms. The user should always know what the program is doing. Sophia aims to create a comprehensible logical framework by defining a small but useful set of fundamental operations and having its capabilities naturally arise from their interaction.

### Consistency

No exceptions. If a programming language is to offer an abstraction of its underlying execution, that abstraction may as well be useful. Sophia implements a well-formed type system that unifies built-in and user-defined data to the greatest extent possible, so that the user is never faced with an inconsistent abstraction.

### Extensibility

The most useful language is one that the user can make their own. Sophia supports user-defined instances of its fundamental constructs - modules, types, operators, functions. Programs can be linked together to create highly modular systems to suit a wide domain of purposes.

## Installation

The Sophia 0.3 interpreter can be run in Python 3.9 or newer with the file `sophia.py` set as the start-up file. The interpreter imports only modules that are available in the Python standard library; it is only known to work on Windows 10, but it should in theory function on Unix operating systems. The interpreter currently executes the file `test.sophia` found in the same directory.