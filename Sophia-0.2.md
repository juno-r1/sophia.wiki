# 0. Introduction

This reference manual describes and defines the Sophia programming language. Sophia is a high-level general-purpose procedural programming language oriented around the actor model.

## 0.1. Implementation

This reference is written using natural language for the benefit and understanding of the user. Should this create ambiguities or difficulties in implementation, more exact definitions will be provided. This reference defines Sophia; therefore, any implementation that exactly reproduces the behaviours defined by this reference is a valid implementation of Sophia.

## 0.2. “Hello, world!”

The example program below demonstrates a classic “Hello, world!” program:

```
print(‘Hello, world!’)
```

That’s literally it. That’s literally all you have to do. You get the point.

# 1. Program structure

This section describes the program syntax parsing behaviour of Sophia. The Sophia interpreter takes as its initial input a plain text file with the file extension `.sophia`. In the parsing stage of execution, the input undergoes two passes: lexical analysis, which generates a sequence of tokens, and parsing, which generates a tree of tokens.

The parsing stage may occur multiple times, and may occur during program execution. There are several constructs that invoke parsing, such as the link statement (of the linked module) and the meta-statement (of the enclosed string).

## 1.1. Line structure

### 1.1.1. Logical lines

A logical line is a non-empty sequence of characters terminated by a newline character. A logical line contains a single statement – statements cannot cross logical line boundaries, nor can multiple statements be written on the same line. The interpreter ignores empty lines or lines that only contain a comment.

### 1.1.2. Comments

A comment starts with two forward slashes (//) occurring outside of a string. A comment signals the end of a logical line, and is ignored by the parser.

### 1.1.3. Indentation

Indentation is a syntactic feature that determines the grouping of statements. Indentation is represented by tabs; the number of tabs before the beginning of the statement indicates the level of indentation. Spaces cannot be used for indentation; the interpreter rejects files written in this way.

Some statements have a statement “body” associated with them; the body must be indented exactly one level more than the head statement. Below is an example of a correctly indented program.

```
for i in 0:11:1:
    if i % 2 = 0:
        print(fib(i))
    else:
        continue
    print('!')
```

Here is the same program with indentation errors:

```
for i in 0:11:1:
        if i % 2 = 0: // Cannot increase indent by more than 1
        print(fib(i)) // Expected indent after statement
    else:
    continue // Expected indent after statement
        print('!') // Unexpected indent
```

### 1.1.4. Whitespace

Spaces are used as whitespace that separates tokens. Tabs cannot be used for this purpose, since they are parsed as indicating indentation. Whitespace is not necessary before or after operators, parentheses, and some special characters; it is necessary in all other instances. Whitespace is necessary to separate unary and binary operators.

# 2. Data model

## 2.1. Values

Values are stored in name bindings. A name binding contains a name, a reference to a value, and a reference to a type. The type is associated with the name and not the value - the value has no intrinsic type at runtime, even if it conforms to the constraints of a built-in concrete type.

All values are immutable. Existing values cannot be modified; instead, new values can be constructed using operations that operate on existing values and return new values. Once a value is bound to a name, it remains accessible until a different value is bound to the same name, and it remains in memory until the routine in which the name is bound is terminated.

Many Sophia constructs are first-class values. Modules, types, operators, functions, and instances of active processes support all base operations. Note that certain operations, such as assignment of an operator, may require special syntax due to the parsing of operators.

## 2.2. Types

A type is defined as a set of constraints that a value of its type must conform to and a set of operations that can be performed upon a value of its type. A name associated with a given type permits the application of the type operations of that type and of all supertypes to the bound value. The hierarchy of built-in types and the type operations for built-in types are described in the reference for the standard library.

### 2.2.1. Consistency of type

An important principle of Sophia is consistency of type. This principle requires that all values of a given type behave equivalently, no matter their underlying representation. This naturally entails that built-in values and user-defined values of the same type behave equivalently. For instance, values of the ``function`` type have the same interface regardless of whether they are user-defined routines or calls to the underlying architecture.

## 2.3. Namespaces

A namespace is a set of name bindings associated with a routine. When a name is bound, it is stored in the namespace of the current routine. A bound name can only be assigned to in its own namespace, but it can be referenced from any namespace that can access it.

# 3. Expressions

An expression is a statement that evaluates to a value. Expressions can be nested. There are various forms that expressions can take in Sophia.

## 3.1. Values

A value in this context refers to an atomic token that can be used as an operand. Below follow the various ways of representing values.

### 3.1.1. Literals

Numbers and strings are interpreted as literals, and evaluate to the values they represent. Strings are written enclosed in single or double quotation marks. Literals are evaluated at parse time, and are initialised as specific types according to their format. For example, a number written with a decimal point will always initialise as `real`.

```
1 // Initialises an integer
1.1 // Initialises a real
'1.1' // Initialises a string
```

### 3.1.2. Names

Names are evaluated as the values to which they are bound. Certain operations also check this value against the type to which the name is bound. If the interpreter encounters an unbound name in an expression - a name that is not bound in the scope in which it is used - it throws an error.

An unqualified name is a name provided without context. When an unqualified name is referenced, the interpreter searches first the current namespace, and then ascends through all parent namespaces in order to get the bound value. If the name cannot be found, an error is thrown.

A qualified name is a name that is specified to be bound in a given namespace. It takes the form of several names joined by dots, functioning like an address. When a qualified name is referenced, the interpreter first gets the value bound to the first specified name, and then searches the namespace of the value to find the next name, and so on. If a referenced name has no namespace, the next given name is treated as a type operation of that name's type. The namespace of the name's type is instead searched for the specified operation.

```
a // Unqualified name
a.b // Qualified name
a.b() // Type operation
```

### 3.1.3. Parentheses

#### 3.1.3.1. Arithmetic brackets

Arithmetic brackets are written with parentheses and indicate precedence of operations in an expression. The contents of arithmetic brackets are evaluated as their own sub-expression.

```
(1 + 2) // Arithmetic brackets
```

#### 3.1.3.2. Sequence definition

A sequence definition is written inside square brackets. Values in a sequence definition are separated by commas. If the the use of the colon operator to define key-value pairs is detected, a record is created; otherwise, a list is created.

```
[1, 2, 3] // List definition
[‘a’: 1, ‘b’: 2, ‘c’: 3] // Record definition
```

#### 3.1.3.3. Meta-statement

The meta-statement is Sophia’s primary tool for meta-programming. It is written inside braces; the expression inside the braces must evaluate to a string. When the interpreter encounters a meta-statement, it attempts to parse the string as a valid statement and execute it accordingly.

```
{‘for i in 0:10:1:’ | ‘\n\t’ | ‘print(i)’} // Meta-statement identical to the beneath code:
for i in 0:10:1:
    print(i)
```

The meta-statement can also be used to emulate macro functionalities. It suffices to define a string (or a routine that returns a string) that will execute as desired and then invoke the meta-statement.

```
str pi: '3.14' // Macro
{pi} // 3.14
```

## 3.2. Operators

Operators are routines that perform an operation on one or two operands. They are convenient in that they can be called using operator notation instead of using function call syntax. As with all routines, operators specify the types of their operands and the type of their return value. If any of these type checks fail, an error is thrown.

### 3.2.1. Arithmetic operators

Arithmetic operators are valid for operands of type `number`. The return value of an arithmetic operator is automatically internally cast to an appropriate concrete subtype of `number`, attempting to match the type of the operands from left to right, but the actual return type of the operator is still `number`.

Sophia does not implement a specific division-by-zero error. Instead, passing a divisor that evaluates to 0 causes the division and modulo operators to return `null`, causing a type error.

In order to be able to implement user-defined operators, it is necessary for all unary operators to have the highest precedence of operators. **Note that this means that negation takes precedence over exponentiation.**

The built-in arithmetic operators follow below:

| Syntax | Operator | Return type | Operand types |
|---|---|---|---|
| `+x` | Identity | `number` | `number` |
| `-x` | Negation | `number` | `number` |
| `x + y` | Addition | `number` | `number`, `number` |
| `x - y` | Subtraction | `number` | `number`, `number` |
| `x * y` | Multiplication | `number` | `number`, `number` |
| `x / y` | Division | `number` | `number`, `number` (non-zero) |
| `x ^ y` | Exponentiation | `number` | `number`, `number` |
| `x % y` | Modulo | `number` | `number`, `number` (non-zero) |

### 3.2.2. Comparison operators

Comparison operators have return type `boolean`. The equality and inequality operators have operand types `untyped`; the others have operand types `number`. Equality and inequality are evaluated purely by identity of binary data; two names of different types can be equal if they evaluate to identical values.

The built-in comparison operators follow below:

| Syntax | Operator | Return type | Operand types |
|---|---|---|---|
| `x = y` | Equality | `boolean` | `untyped`, `untyped` |
| `x != y` | Inequality | `boolean` | `untyped`, `untyped` |
| `x < y` | Less-than | `boolean` | `number`, `number` |
| `x > y` | Greater-than | `boolean` | `number`, `number`|
| `x <= y` | Less-than-or-equal | `boolean` | `number`, `number` |
| `x >= y` | Greater-than-or-equal | `boolean` | `number`, `number`|

### 3.2.3. Logical operators

Logical operators have return type `boolean` and are valid for operands of type `boolean`. Sophia has no notion of "truthiness" - these operators are *only* valid for Boolean values.

The built-in logical operators follow below:

| Syntax | Operator | Return type | Operand types |
|---|---|---|---|
| `not x` | Logical negation | `boolean` | `boolean` |
| `x and y` | Logical intersection | `boolean` | `boolean`, `boolean` |
| `x or y` | Logical union | `boolean` | `boolean`, `boolean` |
| `x xor y` | Logical inequality | `boolean` | `boolean`, `boolean` |

### 3.2.4. Sequence operators

Arithmetic operators are valid for operands of type `sequence`. For the intersection and union operators, both operands must be of the same concrete type - for example, a string and a list cannot be concatenated.

The intersection operator filters one sequence to the values in another. It returns a sequence that is the set of values in the 1st operand that are also in the 2nd operand. The intersection operator is not commutative.

The union operator concatenates sequences. It returns a sequence that is the concatenation of the 1st and 2nd operands. The union operator is not commutative.

The built-in sequence operators follow below:

| Syntax | Operator | Return type | Operand types |
|---|---|---|---|
| `x & y` | Intersection | `sequence` | `sequence`, `sequence` |
| `x \| y` | Union | `sequence` | `sequence`, `sequence` |
| `x in y` | Membership | `boolean` | `untyped`, `sequence` |

### 3.2.5. Special operators

There are two operators that have special syntactic functions. The comma operator groups values together as parameters, as arguments, and in sequence definition. Internally, the comma operator provides an iterable list of values, but it cannot be used where a value of type `sequence` can be used.

The colon operator can take two or three operands. With two operands, the colon operator defines a key-value pair in a record. With three operands, the colon operator defines a slice that can construct a list of numbers or be iterated over. Internally, slices are lazily evaluated when iterated over, and therefore provide performance benefits over using an equivalent list. Slices are defined with the first two operands being inclusive of the desired range.

```
a(x, y) // Comma operator for arguments
[x, y] // Comma operator for sequence definition

[x: y] // Colon operator for key-value pair
[x:y:z] // Colon operator for a list of numbers of every zth element from x to y inclusive
for i in x:y:z: // Colon operator for an iterable range of numbers of every zth number from x to y inclusive
    print(i)
```

### 3.2.6. Subscription

The subscription of a name of type `sequence` selects and returns an item or a slice of items from the sequence. Slicing a record returns the specified elements of the record as a new record.

```
a[x] // Returns the element at index i
a[x:y:z] // Returns a sequence of the same type of every zth element from x to y inclusive
```

### 3.2.7. Function calls

A function call calls a function with 0 or more arguments. Arguments are comma-separated. The number of arguments provided must be the same as the number of parameters associated with the function. Some built-in functions are currently able to take a variable number of arguments; user-defined functions must take a list of arguments to achieve the same effect.

When a function is called, a new routine is spawned and a new namespace is created. The arguments are checked for type and bound to their parameters - the parameter names are reserved and cannot be assigned to. The body of the function's definition is then executed asynchronously.

Function calls are evaluated lazily - that is, the calling routine and the called routine execute asynchronously until the result of the called routine is required. In some contexts, this means that a function call returns a future instead of its return value. The calling routine only blocks - halts execution - to await the result of the future when an operation is performed that requires the resolution of the future.

```
int x (int n):

    return n + 1

int a: x(1) // Returns future; executes asynchronously
print(a) // Blocks to await future

int a: x(1) + 2 // Blocks immediately; executes synchronously
```

Sophia does not currently implement tail call optimisation due to the added complexity of asynchronicity in implementation.

## 3.3. Operator precedence

The precedence of operators is given below, from highest (strongest binding) to lowest (weakest binding). Operators in the same row have the same precedence and are parsed from left to right.

| Operator | Name |
|---|---|
| `+ - not` | Unary operators |
| `^` | Exponentiation |
| `* / %` | Multiplication, division, modulo |
| `+ -` | Addition, subtraction |
| `& \|` | Intersection, union |
| `< > <= >=` | Comparison operators |
| `= != in` | Equality, inequality, membership |
| `xor` | Logical inequality |
| `and` | Logical intersection |
| `or` | Logical union |