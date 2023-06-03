# Sophia 0.6

Sophia is a general-purpose procedural programming language oriented around multiple dispatch and the actor model. The language arose from the need for a consistent and extensible programming framework, as well as a desire to implement the actor model in a procedural paradigm. It is suitable for a large domain of applications, for beginner users who want to quickly write useful programs as well as experienced users who want to make use of the powerful capabilities of concurrency.

## Principles

### Transparency

Sophia is born out of a dissatisfaction with magic methods, opaque data structures, and forced paradigms. The user should always know what the program is doing. Sophia aims to create a comprehensible logical framework by defining a small but useful set of fundamental operations and having its capabilities naturally arise from their interaction.

### Consistency

No exceptions. If a programming language is to offer an abstraction of its underlying execution, that abstraction may as well be useful. Sophia implements a well-formed type system that unifies built-in and user-defined data to the greatest extent possible, so that the user is never faced with an inconsistent abstraction.

### Extensibility

The most useful language is one that the user can make their own. Sophia supports user-defined instances of its fundamental constructs - modules, types, operators, functions - that can be extended trivially with the power of multiple dispatch. Programs can be linked together to create highly modular systems to suit a wide domain of purposes.

## Installation

The Sophia 0.6 interpreter can be run in Python 3.9 or newer with the file `run.py` set as the start-up file. The interpreter imports only modules that are already available in the Python standard library. It is known to work on Windows 10, but should also - in theory - function on Unix operating systems. The interpreter is currently set to execute the file `sophia\main.sph`. Sophia files are plain text files, so you can easily make your own files in the `sophia` working directory and set `run.py` to run them.

The interpreter is importable as a Python module. So long as the interpreter files are structured as they are here, a program such as the one below should run. Make sure to use the `if __name__ == '__main__'` guard required by Python `multiprocessing` to ensure proper execution. The full documentation of the import hook varies between version and is therefore found in a version's language reference.

```
import sophia

if __name__ == '__main__': # Ensure use of multiprocessing guard

    runtime = sophia.runtime('main.sph') # Interpreter object
    result = runtime.run() # Return value of program is accessible in Python
```