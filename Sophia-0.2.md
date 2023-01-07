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
for i in 0:10:1:
    if i % 2 = 0:
        print(fib(i))
    else:
        continue
    print('!')
```

Here is the same program with indentation errors:

```
for i in 0:10:1:
        if i % 2 = 0: // Cannot increase indent by more than 1
        print(fib(i)) // Expected indent after statement
    else:
    continue // Expected indent after statement
        print('!') // Unexpected indent
```

### 1.1.4. Whitespace

Spaces are used as whitespace that separates tokens. Tabs cannot be used for this purpose, since they are parsed as indicating indentation. Whitespace is not necessary before or after operators, parentheses, and some special characters; it is necessary in all other instances. Whitespace is necessary to separate unary and binary operators.

## 1.2. Symbols

Identifiers are composed of sequences of alphanumeric characters and the symbols `_` and `.`. Any other sequence of symbols other than `//` is parsed as an operator. For example, the sequence "a.b+c>=d" is parsed as `a.b + c >= d`.

### 1.2.1. Reserved keywords

An identifier that is a reserved keyword will automatically be interpreted as serving a special function, and cannot be used as a generic name. The reserved keywords are as follows:
| Keyword | Type |
|---|---|
| `if while for else assert constraint return link` | Statement-identifying keywords |
| `is extends` | Joining keywords |
| `continue break` | Control flow keywords |
| `true false null` | Value keywords |
| `not and or xor in` | Lexical operators |
| | Built-in names |

# 2. Data model

## 2.1. Values

Values are stored in name bindings. A name binding contains a name, a reference to a value, and a reference to a type. The type is associated with the name and not the value - the value has no intrinsic type at runtime, even if it conforms to the constraints of a built-in concrete type.

All values are immutable. Existing values cannot be modified; instead, new values can be constructed using operations that operate on existing values and return new values. Once a value is bound to a name, it remains accessible until a different value is bound to the same name, and it remains in memory until the routine in which the name is bound is terminated.

Many Sophia constructs are first-class values. Modules, types, operators, functions, and instances of active routines support all base operations. Note that certain operations, such as assignment of an operator, may require special syntax due to the parsing of operators.

Bound routines can be made to function like mutable data structures by mutating their namespaces. However, they are still considered to be immutable for these reasons:
* A routine's namespace cannot be directly mutated by other routines. A routine can only ever mutate its own namespace.
* The routine itself cannot be mutated. A routine will always execute the code that it is an instance of. For example, a type cannot be made to suddenly be another type halfway through a type check.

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

Numbers, strings, and the keywords `true false null` are interpreted as literals, and evaluate to the values they represent. Strings are written enclosed in single or double quotation marks. Literals are evaluated at parse time, and are initialised as specific types according to their format. For example, a number written with a decimal point will always initialise as `real`.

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

Providing a comma-separated list of indices iteratively accesses nested sequences to retrieve the specified item or slice of items.

```
a[x] // Returns the element at index x
a[x, y] // Returns the element at index y of sequence a[x]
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

#### 3.2.7.1. Type operation calls

Type operations are functions that are applied to a value of a given type. The value bound to the specified name is always passed in as the first argument of the type operation; they are therefore called with dot notation, as such:

```
list a: [1, 2, 3]
print(a.length()) // Prints 3
```

A name can access the type operations of its bound type and all of its supertypes.

### 3.2.8. Routine operators

The routine operators operate on active routines. Using these three operators is key to utilising Sophia to its greatest extent. The interaction and mutation of routines and their namespaces can be used to implement mutable data structures to the user's requirements and create highly modular networks of actors.

#### 3.2.8.1. Bind operator

The bind operator `<-` binds a future to a name, where it is known as a "bound routine" - as compared to an "unbound routine", which is an active process that cannot be referenced by name. This operator can be used to take advantage of the lazy evaluation of function calls and bind an instance of a function to a name. A bound routine's type describes the type of its return value, and *not* the type of the value itself, since attempting to evaluate a bound routine causes it to resolve to its return value.

The bind operator constitutes an expression, which allows it to be used in assert statements.

#### 3.2.8.2. Send operator

The send operator `->` sends a message to a bound routine. A routine has a message queue that it can receive data from - in Sophia, this is done using the following operator. So long as a bound routine's name is known, a message can be sent to it regardless of whether it is in scope or not. A message can consist of any value *or* `null`.

#### 3.2.8.3. Receive operator

The receive operator `*` reads a message from the current routine's message queue and binds it to a name. If there are no messages in the queue, the routine blocks until a message is received.

Unlike assignment, the receive operator constitutes an expression, which allows it to be used in assert statements.

#### 3.2.8.4. Use of operators

The use of the routine operators is best understood together, since they are most useful when they are used together.

```
int x ():

    return *n + 1 // Receives a value and binds it to n

a <- x() // Binds an instance of x to a
1 -> a // Sends a value to routine a
print(a) // Resolves a and prints its return value
```

## 3.3. Operator precedence

The precedence of operators is given below, from highest (strongest binding) to lowest (weakest binding). Operators in the same row have the same precedence and are parsed from left to right.

| Operator | Name |
|---|---|
| `+ - not` | Unary operators |
| | User-defined binary operators |
| `^` | Exponentiation |
| `* / %` | Multiplication, division, modulo |
| `+ -` | Addition, subtraction |
| `& \|` | Intersection, union |
| `< > <= >=` | Comparison operators |
| `= != in` | Equality, inequality, membership |
| `xor` | Logical inequality |
| `and` | Logical intersection |
| `or` | Logical union |
| `->` | Send operator |
| `<-` | Bind operator |
| `:` | Colon operator |
| `,` | Comma operator |
| `() [] {}` | Parentheses |

# 4. Simple statements

## 4.1. Expressions

Expressions are themselves statements. They do not have to be combined with other statements to affect a program's state. An expression that has no side effects, such as `null`, can be used as a no-op.

```
print('Hello, world!') // Expression with side effect
null // No-op
```

## 4.2. Keywords

Sophia has two keywords that constitute statements; both affect the control flow of loops. The `continue` keyword immediately skips the current iteration of an enclosing loop. The `break` keyword immediately ends an enclosing loop and executes the loop's else statement if it has one.

```
while true:
    print(1) // Prints 1 forever
    continue
    print(2) // Never prints 2

while true:
    print(1) // Prints 1 once
    break
    print(2) // Never prints 2
else:
    print(3) // Prints 3
```

## 4.3. Assignment

An assignment creates a name binding in the current namespace. A name binding binds a name to a value and a type.

```
a: 1 // Untyped assignment
integer a: 1 // Typed assignment
```

If the specified name does not exist in the current namespace, a new binding is created. Otherwise, the existing binding is updated. If the name is reserved in the current namespace, an error is thrown.

If the assignment is typed, the value is checked for that type and the binding is updated with both the new value and the new type. If the value is untyped, the value is checked for the type already bound to the name. If there was no existing binding, the value is checked for the type `untyped`.

In order to change the type of a name to `untyped`, it must be explicitly typed as `untyped`.

## 4.4. Return statement

A return statement evaluates a given expression and immediately terminates the enclosing routine, yielding the evaluated value as its return value. The return value is checked for the return type of the routine.

```
int x ():

    return 1 // Returns 1 and checks its type

print(x()) // Prints 1 
```

Using a return statement in a type definition will make that type inaccessible when it is executed. This is not the expected behaviour for a type; only do this if this behaviour is useful.

## 4.5. Link statement

The link statement finds at least one named module and binds it to the current namespace.

```
link x, y, z // Links the modules "x.sophia", "y.sophia", "z.sophia"
```

When this statement is executed, the interpreter performs these steps for each specified name:
* A file is found with the specified name and the file extension `.sophia`. If no such file exists, an error is thrown.
* A new routine is created. The linked module is parsed and executed asynchronously.
* When execution of the linked module ends, the routine remains active and bound to the current namespace. Any bindings created during execution of the linked module are accessible.

Accessing the namespace of a linked module is not guaranteed to return the requested value, since the module may not have reached a point of execution where the requested binding exists. To mitigate this problem, the user may use an assert statement, or the user may make the linked module send the linking module a message to signal that it has finished execution. An example of this follows below:

```
// Module "main.sophia"
link x // Links x.sophia
assert *ready: // Blocks until safe to execute the following statement
    print(x.a) // Prints 1
```
```
// Module "x.sophia"
a: 1 // Bind to namespace
true -> main // Send ready message to main
// Because x is linked and bound to main's namespace, the address "main" is accessible to x
```

Linked modules persist until the linking routine ends. The linking routine terminates all linked modules when it ends.

# 5. Compound statements

Compound statements consist of two parts. The first line of the statement is called the "head", which contains information specific to the statement. Head statements always end with colons. Every following line with a higher indentation level than the head is called the "body", and is executed after.

## 5.1. If statement

The if statement is a structure for conditional control. The head takes an expression that evaluates to `boolean`. If the expression is `false`, the body is passed and the next statement is executed. If the expression is `true`, the body is executed and all subsequent else statements are passed.

```
if false:
    print(0) // Passed
else if true:
    print(1) // Prints 1
else:
    print(2) // Passed
```

## 5.2. While statement

The while statement is a structure for conditional iteration. The head takes an expression that evaluates to `boolean`. If the expression is `false`, the body is passed and the next statement is executed. If the expression is `true`, the body is executed and all subsequent else statements are passed, unless `break` is invoked.

```
i: 0
while i < 10:
    print('!') // Prints ! 10 times
    i: i + 1
```

## 5.3. For statement

The for statement iterates over a sequence. The head takes a name - the loop index - and a name of type `sequence`. For every item in the sequence, the item is bound to the index and the body is executed. When every item in the sequence has been used, the index is unbound, the loop ends, and all subsequent else statements are passed, unless `break` is invoked.

```
list a: [1, 2, 3]
for i in a:
    print(i) // Prints 1, then 2, then 3
```

The loop index is not a reserved name. The user is free to rebind it, but the bound value will be lost at the start of the next iteration.

## 5.4. Assertion

An assertion is a structure that asserts the existence and type of a set of names. The head checks from left to right that the value bound to each specified name is not `null` and is of the specified type. If every check succeeds, the body is executed. If any check fails, the else statement (if present) is executed.

```
x: [1, 2, 3]
assert list x, *y:
    print(x.length()) // If y is not null, prints 3
else:
    print('!') // If y is null, prints !
```

Since routines that end unexpectedly or end without explicitly returning return `null`, the use of an assertion on a bound routine can implement the supervisor pattern for the current routine.

## 5.5. Function definition

A function definition defines a user-defined function.

The head of the function definition defines the function's name, its return type, and the name and type of each of its parameters. The name of the function may be any unreserved name. The body of the function definition is executed when the function is called, but not during definition.

When a function definition is executed, a new routine is created. The parameters are reserved names in the routine's namespace. The passed arguments are checked for type and bound to the routine's namespace.

The syntax of a function definition is as follows. Routine definitions are conventionally spaced with empty lines for clarity.

```
int x (int y, int z):

    return y + z

print(x(1, 2)) // Prints 3
```

## 5.6. Operator definition

An operator definition defines a user-defined operator.

An operator definition functions identically to a function definition, with the exception that its name must be any unreserved operator.

```
int ++ (int x):

    return x + 1

a: 1
print(++a) // Prints 2
```

## 5.7. Type definition

A type definition defines a user-defined type.

The head of the type definition defines the type's name and its supertype, if specified; otherwise, the type extends `untyped`. The name of the type may be any unreserved name. The body of the type definition is executed during definition, and also whenever a value is checked for its type.

When a type definition is executed, it creates a type routine and binds it to the type's name. Any function defined in the type definition whose first parameter is the type's name is bound to the type as a type operation. When initial execution has ended, the routine resets to its initial point of execution, but with a persistent namespace. Whenever a value is checked against the type, it is bound in the type's namespace to the type's name, and the routine is executed again. The execution of a type routine is equivalent to the type's type check.

Type routines persist until the routine in which the type is defined ends. The defining routine terminates all bound type routines when it ends.

The syntax of a function definition is as follows. Routine definitions are conventionally spaced with empty lines for clarity.

```
type a: // Alias of untyped

    null

type b extends int: // Alias of int

    null

type even extends int:

    constraint:
        even % 2 = 0

    int half (even): // Type operation

        return even / 2

even a: 2 // Succeeds
print(a.half()) // Prints 1
even b: 1 // Throws error
```

When a value is checked for type, a stack of supertypes is generated, ending with the first built-in type that the type extends. The value is checked first for the built-in type and then for every subtype in the stack, ending with the specified type. If the execution of every type routine is successful, the value is of the specified type.

### 5.7.1. Constraints

Constraints are structures used in type definitions that test the properties of the checked value. The head is empty, and the body consists of one or more expressions that evaluate to `boolean`. If all of the expressions evaluate to `true`, the type check continues. If any of the expressions evaluate to `false`, the type check fails.

```
constraint:
    x % 2 = 0
    x > 1
    x in y
```

# 6. Standard library

This section describes Sophia's standard library. Sophia's base functionality is derived entirely from its built-in types, their type operations, and a few built-in functions that make calls to the underlying architecture. Sophia's built-in operators are not described in this section because they have already been extensively described in 3.2.

Functions are listed with their return type and the types of their (unnamed) parameters. If a function returns `null`, its return type is listed as `null`. Types are listed with their supertype and alias, if one exists.

## 6.1. Built-in functions

`null print (untyped, ..., untyped)`

Converts all arguments to strings, then writes the strings to standard output separated by spaces and followed by a newline.

`string input (string)`

Writes a string to standard output, reads the user's input from standard input, and returns the input as a string.

`null error (string)`

Invokes the error protocol for the enclosing routine. The optional string argument is an error message that can be written to standard output.

## 6.2. Built-in types

`untyped`

Base type and the default type that is assumed when a name is bound without a specified type. It has no constraints and only type operations for raw binary values.

`process (untyped)`

The type of a bound routine. Values of this type are valid targets for routine operators.

`routine (untyped)`

The type of all routines. Values of this type can have routines instanced from them.

`module (routine)`

Module type. Values of this type are valid targets for the link statement.

`type (routine)`

Type type. Values of this type are valid targets for type checking and can define type operations. This is the type of all built-in types and all user-defined types.

`operator (routine)`

Operator type. Values of this type can be called using operator syntax.

`function (routine)`

Function type. Values of this type can be called using function call syntax.

`value (untyped)`

Value type. This type represents singular data elements.

`boolean (value, alias: bool)`

Boolean type. Values of this type are valid operands for logical operators.

Sophia has no concept of "truthiness" - conditional statements and logical operators *must* take Booleans or expressions that evaluate to Booleans. Booleans are not interoperable with numbers; conversion is required to use one as the other. This type does not include `null`.

`number (value)`

Number type. Values of this type are valid operands for arithmetic operators. Operators that return values of this type implement a data type of one of this type's subtypes.

`integer (number, alias: int)`

Integer type. This type represents the set of integers from negative to positive infinity.

`float (number)`

Float type. This type represents the set of floating-point numbers as defined by IEEE-754.

`real (number)`

Real type. This type represents the set of rational numbers from negative to positive infinity. The representation of irrational numbers poses some problems, computationally speaking, so this name remains inaccurate for the foreseeable future.

`sequence (untyped)`

Sequence type. This type represents sequence data structures. Sequences contain a non-negative number of values. Sequences support subscription, slicing, and iteration.

`string (sequence, alias: str)`

String type. This type represents strings as a sequence of values of Unicode code points. The values themselves are not directly accessible; accessing a single character in a string using subscription instead yields another string of length 1.

`list (sequence)`

List type. This list represents the list data structure, though because of the immutability of values in Sophia, lists are functionally arrays of variable type.

`record (sequence)`

Record type. This type represents the record data structure. Records are ordered by order of insertion. Slicing a record returns another record composed of the nth entries in the original. Iterating over a record yields its keys but not its values.