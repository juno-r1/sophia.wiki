# 0. Introduction

This reference manual describes and defines the Sophia programming language. Sophia is a high-level general-purpose procedural programming language oriented around the actor model.

## 0.1. Implementation

This reference is written using natural language for the benefit and understanding of the user. Should this create ambiguities or difficulties in implementation, more exact definitions will be provided. This reference defines Sophia; therefore, any implementation that exactly reproduces the behaviours defined by this reference and that passes the Harmonia test suite is a valid implementation of Sophia.

## 0.2. “Hello, world!”

The example program below demonstrates a classic “Hello, world!” program:

```
print(‘Hello, world!’)
```

That’s literally it. That’s literally all you have to do. You get the point.

# 1. Program structure

This section describes the program syntax parsing behaviour of Sophia. The Sophia interpreter takes as its initial input a plain text file with the file extension `.sophia`. In the parsing stage of execution, the input undergoes two passes: lexical analysis, which generates a sequence of tokens, and parsing, which generates a tree of tokens.

The parsing stage may occur multiple times, and may occur during program execution. There are several constructs that invoke parsing, such as the link statement (of the linked modules) and the meta-statement (of the enclosed string).

## 1.1. Line structure

### 1.1.1. Lines

A line is a non-empty sequence of characters terminated by a newline character or a comment. The interpreter ignores empty lines or lines that only contain a comment. Error messages refer to the line number on which an exceptional operation occurred.

A logical line is composed of 1 or more lines, all except the last being terminated by a trailing character `,` or `;`. A logical line contains a single statement – statements cannot cross logical line boundaries, nor can multiple statements be written on the same logical line. Logical lines exist to allow the splitting of certain statements and expressions that can sometimes be overly long into several lines. The example below demonstrates such uses.

```
list a: [overly_long_name_a,
         overly_long_name_b,
         overly_long_name_c] # 1 logical line
```

### 1.1.2. Comments

A comment starts with two forward slashes `//` occurring outside of a string. A comment signals the end of a line, and is ignored by the parser.

### 1.1.3. Indentation

Indentation is a syntactic feature that determines the grouping of statements. Indentation is represented by tabs; the number of tabs before the beginning of the statement indicates the level of indentation. Spaces cannot be used for indentation; the interpreter is not designed to parse files written in this way.

Some statements have a statement “body” associated with them; the body must be indented exactly one level more than the head statement. Below is an example of a correctly indented program.

```
for i in 0:10:1:
    if i % 2 = 0:
        print(str.cast(fib(i)))
    else:
        continue
    print('!')
```

Here is the same program with indentation errors:

```
for i in 0:10:1:
        if i % 2 = 0: // Cannot increase indent by more than 1
        print(str.cast(fib(i))) // Expected indent after statement
    else:
    continue // Expected indent after statement
        print('!') // Unexpected indent
```

As shown in 1.1.1, indentation and leading spaces are ignored when the previous line ends with a trailing character.

### 1.1.4. Whitespace

Spaces are used as whitespace that separates tokens. Tabs cannot be used for this purpose, since they are parsed as indicating indentation. Whitespace is not necessary before or after operators, parentheses, and some special characters; it is necessary in all other instances. Whitespace is necessary to separate unary and binary operators.

## 1.2. Symbols

Identifiers are composed of sequences of alphanumeric characters and the symbols `_` and `.`. Any other sequence of symbols other than `//` is parsed as an operator. For example, the sequence "a.b+c>=d" is parsed as `a.b + c >= d`.

### 1.2.1. Reserved keywords

An identifier that is a reserved keyword will automatically be interpreted as serving a special function, and cannot be used as a generic name. The reserved keywords are as follows:
| Keyword | Type |
|---|---|
| `if while for else assert constraint return link` | Statement-identifying keywords |
| `is with extends awaits` | Joining keywords |
| `continue break` | Control flow keywords |
| `true false null` | Value keywords |
| `not and or xor in` | Lexical operators |
| | Built-in names |

# 2. Data model

## 2.1. Values

Values are stored in name bindings. A name binding contains a name, a reference to a value, and a reference to a type. The type is associated with the name and not the value - the value has no intrinsic type at runtime, even if it conforms to the constraints of a built-in concrete type.

All values are immutable. Existing values cannot be modified; instead, new values can be constructed using operations that operate on existing values and return new values. Once a value is bound to a name, it remains accessible until a different value is bound to the same name, and it remains in memory until the routine in which the name is bound is terminated. Bound processes remain in memory until all routines that reference them are terminated.

Many Sophia constructs are first-class values. Modules, types, operators, functions, and bound processes support all base operations. Note that it is not currently possible to reference operators due to them being parsed as operators instead of as names.

Bound processes can be made to function like mutable data structures by mutating their namespaces. However, they are still considered to be externally immutable because routines can only read from and write to their own namespaces.

## 2.2. Types

A type is defined as a set of constraints that a value of its type must conform to and a set of operations that can be performed upon a value of its type. A name associated with a given type permits the application of the type operations of that type and of all supertypes to the bound value. The hierarchy of built-in types and the type operations for built-in types are described in the reference for the standard library.

Built-in types are always accessible. User-defined types are only accessible in the routines in which they are bound. Keep in mind when passing functions between routines that if the function's input and return types aren't bound in the calling routine, an error is thrown.

### 2.2.1. Consistency of type

An important principle of Sophia is consistency of type. This principle requires that all values of a given type behave equivalently, no matter their underlying representation. This naturally entails that built-in values and user-defined values of the same type behave equivalently. For instance, values of the ``function`` type have the same interface regardless of whether they are user-defined routines or calls to the underlying architecture.

## 2.3. Namespaces

A namespace is a set of name bindings associated with a routine. When a name is bound, it is stored in the namespace of the current routine. A bound name can only be referenced and assigned to by the routine in which it is defined.

## 2.4. Error handling

Sophia does not implement the object-oriented style of exception handling. Instead, exceptional operations return the value `null`. `null` represents an absence of data, and is not part of Sophia's type system. Using `null` causes a type error in practically any operation it is used in unless the user handles its presence. Constructs such as assertions are provided for this purpose.

When the interpreter encounters an error condition, it immediately halts execution of the current routine and prints an error message. The exceptional routine then returns `null`. However, all other routines continue to execute as normal - an error will only cause a program to fail completely if it propagates all the way up to the initial routine. The user is encouraged to make use of assertions and the supervisor pattern to prevent uncontrolled cascading failures.

Error messages are short messages printed to standard error that describe the error condition. An error message provides the name of the exceptional routine, the line number of the exceptional operation, and a description of the error condition. The precise format and wording of error messages is not defined in Sophia's specification, may change between version, and should not be relied upon.

# 3. Expressions

An expression is a statement that evaluates to a value. Expressions can be nested. There are various forms that expressions can take in Sophia.

## 3.1. Values

A value in this context refers to an atomic token that can be used as an operand. The various ways of representing values follow below.

### 3.1.1. Literals

Numbers, strings, and the keywords `true false null` are interpreted as literals, and evaluate to the values they represent. Strings are written enclosed in single or double quotation marks. Literals are evaluated at parse time, and are initialised as specific types according to their format. For example, a number written with a decimal point will always initialise as `real`.

```
1 // Initialises an integer
1.1 // Initialises a real
'1.1' // Initialises a string
```

### 3.1.2. Names

Names are evaluated as the values to which they are bound. The value is guaranteed to be of the name's bound type. If the interpreter encounters an unbound name in an expression - a name that is not bound in the routine in which it is used - it throws an error.

Names can have type operations called on them. A name supports the type operations that are defined for its bound type and all of its supertypes. The name is passed as the first argument to the type operation.

```
a // Name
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

The meta-statement is Sophia’s primary tool for meta-programming. It is written inside braces; the expression inside the braces must evaluate to `string`. When the interpreter encounters a meta-statement, it attempts to parse the string as a valid program and execute it accordingly.

```
{‘for i in 0:10:1:’ | ‘\n\t’ | ‘print(str.cast(i))’} // Meta-statement identical to the beneath code:
for i in 0:10:1:
    print(str.cast(i))
```

The meta-statement can also be used to emulate macro functionalities. It suffices to define a string (or a routine that returns a string) that will execute as desired and then invoke the meta-statement.

```
str pi: '3.14' // Macro
{pi} // 3.14
```

## 3.2. Operators

Operators are routines that perform an operation on 1 or 2 operands. They are convenient in that they can be called using operator notation instead of using function call syntax. As with all routines, operators specify the types of their operands and the type of their return value. If any of these type checks fail, an error is thrown.

### 3.2.1. Arithmetic operators

Arithmetic operators are valid for operands of type `number`. The return value of an arithmetic operator is automatically internally cast to an appropriate concrete subtype of `number`, attempting to match the type of the operands from left to right, but the actual return type of the operator is still `number`.

Sophia does not implement a specific division-by-zero error. Instead, passing in a divisor that evaluates to 0 causes the division and modulo operators to return `null`, causing a type error.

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
| `x > y` | Greater-than | `boolean` | `number`, `number` |
| `x <= y` | Less-than-or-equal | `boolean` | `number`, `number` |
| `x >= y` | Greater-than-or-equal | `boolean` | `number`, `number` |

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

There are three operators that have special syntactic functions. The comma operator groups values together as parameters, as arguments, and in sequence definition. Internally, the comma operator provides an iterable list of values, but it cannot be used where a value of type `sequence` can be used.

The colon operator can take two or three operands. With two operands, the colon operator defines a key-value pair in a record. With three operands, the colon operator defines a slice that can construct a list of numbers or be iterated over. Internally, slices are lazily evaluated when iterated over, and therefore provide performance benefits over using an equivalent list. Slices are defined with the first two operands being inclusive of the desired range.

The conditional operator takes three operands. It evaluates the specified condition and returns the first operand if the condition is true and returns the second operand if the condition is false. It can be considered to be like a simple if statement that can be used as an expression.

```
a(x, y) // Comma operator for arguments
[x, y] // Comma operator for sequence definition

[x: y] // Colon operator for key-value pair
[x:y:z] // Colon operator for a list of numbers of every zth element from x to y inclusive
for i in x:y:z: // Colon operator for a slice of every zth number from x to y inclusive
    print(str.cast(i))

x if y else z // Conditional operator
```

### 3.2.6. Subscription

The subscription of a name of type `sequence` selects and returns an item or a slice of items from the sequence. Slicing a record returns the specified elements of the record as a new record.

Providing a comma-separated list of indices iteratively accesses nested sequences to retrieve the specified item or slice of items.

```
a[x] // Returns the element at index x
a[x, y] // Returns the element at index y of sequence a[x]
a[x:y:z] // Returns a sequence of the same type of every zth element from x to y inclusive
```

Because of the immutability of data in Sophia, assignment to an index in a sequence is not supported.

### 3.2.7. Function calls

A function call calls a value of type `callable` with 0 or more arguments. Arguments are comma-separated. The number of arguments provided must be the same as the number of parameters associated with the function. Some built-in functions are currently able to take a variable number of arguments; user-defined functions must take a list of arguments to achieve the same effect.

When a function is called, a new process is spawned and a new namespace is created. The arguments are checked for type and bound to their parameters - the parameter names are reserved and cannot be assigned to. The body of the function's definition is then executed.

By default, function calls execute synchronously. This means that the calling routine waits for the return value of the called routine. However, when the bind operator is used, the function call returns a future immediately and executes asynchronously. The future has the type `process`.

```
num x (num n):

    return n + 1

num a: x(1) // Blocks immediately; executes synchronously
process a <- x(1) // Returns future; executes asynchronously
return *a // Blocks to await return value
```

Sophia does not currently implement tail call optimisation due to the added complexity of asynchronicity in implementation.

#### 3.2.7.1. Type operation calls

Type operations are functions that are applied to a name of a given type. The value bound to the specified name is always passed in as the first argument of the type operation; they are therefore called with dot notation, as such:

```
list a: [1, 2, 3]
return a.length() // Returns 3
```

A name can access the type operations of its bound type and all of its supertypes. Type operations can *only* be called on bound names; they cannot be called on unbound values because the type of an unbound value is unknown.

### 3.2.8. Routine operators

The routine operators operate on active routines. Using these four operators is key to utilising Sophia to its greatest extent. The interaction and mutation of routines and their namespaces can be used to implement mutable data structures to the user's requirements and create highly modular networks of actors.

#### 3.2.8.1. Bind operator

The bind operator `<-` binds a future to a name, where it is known as a "bound routine" or "bound process" - as compared to an "unbound routine", which is an active process that cannot be referenced by name. This operator can be used to take advantage of the lazy evaluation of function calls and bind an instance of a function to a name. Bound routines are of the type `process`.

The bind operator constitutes an expression, which allows it to be used in assertions. It returns the process that was bound, allowing it to be chained with other operations that take processes as arguments.

#### 3.2.8.2. Send operator

The send operator `->` sends a message to a bound routine. A routine has a message queue that it can receive data from - in Sophia, this is done using the following operator. So long as a bound routine's name is known in the current routine, a message can be sent to it. A message can consist of any value *or* `null`.

The send operator returns the process that the message is addressed to, allowing it to be chained with other operations that take processes as arguments.

#### 3.2.8.3. Receive operator

The receive operator `>` reads a message from the current routine's message queue and binds it to a name. If there are no messages in the queue, the routine blocks until a message is received.

The receive operator returns the received message, allowing it to be used in assertions.

#### 3.2.8.4. Resolution operator

The resolution operator `*` returns a bound routine's return value. If the routine is not yet finished, it blocks until the routine returns. This operator can be applied to a bound routine an arbitrary number of times and does not modify the routine in any way.

#### 3.2.8.5. Use of operators

The use of the routine operators is best understood together, since they are most useful when they are used together.

```
num x ():

    return >n + 1 // Receives a value and binds it to n

a <- x() // Binds an instance of x to a
1 -> a // Sends a value to routine a
return *a // Resolves a and returns its return value
```

### 3.2.9. Null handling operators

Sophia has several operations to handle the `null` value, since improper handling of `null` tends to result in cascading failure of programs. These operators can be used to "neutralise" operations that might return `null`, or to allow use of nullable operations in conditional statements that take values of type `boolean`.

#### 3.2.9.1. Safety operator

The safety operator `?` takes a nullable value. It returns `true` for values of type `untyped` and returns `false` for `null`.

#### 3.2.9.2. Unsafety operator

The unsafety operator `!` takes a value of type `untyped`. It returns `null` for any "falsy" or "empty" value - `false`, `0`, `''`, `[]` - and returns the input value for any other value. It is only really useful in assertions; otherwise, the unsafety operator actively undermines Sophia's principles and mostly exists as a joke.

## 3.3. Operator precedence

The precedence of operators is given below, from highest (strongest binding) to lowest (weakest binding). Operators in the same row have the same precedence and are parsed from left to right.

| Operator | Name |
|---|---|
| `+ - not <-` | Unary operators (including bind)|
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
| `if ... else` | Conditional operator |
| `->` | Send operator |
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
    print('a') // Prints a forever
    continue
    print('b') // Never prints b

while true:
    print('a') // Prints a once
    break
    print('b') // Never prints b
else:
    print('c') // Prints c
```

## 4.3. Assignment

An assignment creates a name binding in the current namespace. A name binding binds a name to a value and a type.

```
a: 1 // Untyped assignment
num a: 1 // Typed assignment
```

If the specified name does not exist in the current namespace, a new binding is created. Otherwise, the existing binding is updated. If the name is reserved in the current namespace, an error is thrown.

Multiple assignment performs multiple assignments simultaneously. The expressions given to all of the assignments are evaluated before the binding occurs. A multiple assignment is written as such.

```
num a: 1; num b: 2
a: b; b: a // a = 2; b = 1
```

If the assignment is typed, the value is checked for that type and the binding is updated with both the new value and the new type. If the value is untyped, the value is checked for the type already bound to the name. If there was no existing binding, the value is checked for the type `untyped`.

In order to change the type of a name to `untyped`, it must be explicitly re-typed as `untyped`.

## 4.4. Return statement

A return statement evaluates a given expression and immediately terminates the enclosing routine, yielding the evaluated value as its return value. The return value is checked for the return type of the routine.

```
num x ():

    return 1 // Returns 1 and checks its type

return x() // Returns 1 
```

Type routines are expected to return either the cast value on a success or `null` on a failure. Using a return statement in a type definition will cause the returned value to be interpreted as a valid value of the given type regardless of whether it actually conforms to its constraints. This is not the expected behaviour for a type; only do this if this behaviour is useful.

Events are able to return as many times as desired; the return statement only ends the current iteration of the event.

Modules can also use return statements. This can be useful when the module is linked, or to return a value to the implementation hook.

## 4.5. Link statement

The link statement finds at least one named module, binds it to the current namespace as a process, and executes it. The file name of the module must be a valid and unreserved name.

```
link x, y, z // Links the modules "x.sophia", "y.sophia", "z.sophia"
```

When this statement is executed, the interpreter performs these steps for each specified name:
* A file is found with the specified name and the file extension `.sophia`. If no such file exists, an error is thrown.
* A new routine is created. The spawned process is bound to the linking routine as a bound routine.
* The linked module is parsed and executed asynchronously.

The linked module is of the type `process` and uses the process interface. The behaviour of importing modules in other languages can be replicated by making the linked module return a record of its namespace and resolving it. However, the link statement is more powerful than a normal import, as the linked module executes normally and is accessible as a bound routine, allowing interaction between modules.

```
// Module "main.sophia"
link x // Links x.sophia
1 -> x // Sends value to x
return *x // Returns 1
```
```
// Module "x.sophia"
return >n // Awaits message from main
```

# 5. Compound statements

Compound statements consist of two parts. The first line of the statement is called the "head", which contains information specific to the statement. Head statements always end with colons. Every following line with a higher indentation level than the head is called the "body", and is executed after.

## 5.1. If statement

The if statement is a structure for conditional control. The head takes an expression that evaluates to `boolean`. If the expression is `false`, the body is passed and the next statement is executed. If the expression is `true`, the body is executed and all subsequent else statements are passed.

```
if false:
    return 0 // Passed
else if true:
    return 1 // Returns 1
else:
    return 2 // Passed
```

## 5.2. While statement

The while statement is a structure for conditional iteration. The head takes an expression that evaluates to `boolean`. If the expression is `false`, the body is passed and the next statement is executed. If the expression is `true`, the body is executed and all subsequent else statements are passed, unless `break` is invoked.

```
num i: 0
while i < 10:
    print('!') // Prints ! 10 times
    i: i + 1
```

## 5.3. For statement

The for statement iterates over a sequence. The head takes a name - the loop index - and an operand of type `iterable`. For every item in the sequence, the item is bound to the index and the body is executed. When every item in the sequence has been used, the index is unbound, the loop ends, and all subsequent else statements are passed, unless `break` is invoked.

```
list a: [1, 2, 3]
for i in a:
    print(str.cast(i)) // Prints 1, then 2, then 3
```

The loop index is not a reserved name. The user is free to rebind it, but the bound value will be lost at the start of the next iteration.

## 5.4. Assertion

An assertion is a structure that asserts the validity of a set of axioms. The head checks from left to right that each specified operation does not evaluate to `null` or cause an error condition. Assertions can check:
* The existence and type of a name.
* The validity of a sequence index.
* The return value of an operation.

If every check succeeds, the body is executed. If any check fails, the else statement (if present) is executed.

```
x: [1, 2, 3]
assert list x, x[2]:
    return x[2] // Returns 3
else:
    return 0

x: [1, 2]
assert list x, x[2]: // Catches out-of-bounds error
    return x[2]
else:
    return 0 // Returns 0
```

Since routines that end with an error condition or end without explicitly returning return `null`, the use of an assertion when resolving a bound routine can implement the supervisor pattern for the current routine. Take this somewhat contrived example:

```
num nullable (num n):

    if n >= 0:
        return n
    else:
        return null

process x <- nullable(-1)
assert *x: // Catches null return
    a: *x
else:
    print('?') // Prints ?
```

## 5.5. Function definition

A function definition defines a user-defined function.

The head of the function definition defines the function's name, its return type, and the name and type of each of its parameters. The name of the function may be any unreserved name. The body of the function definition is executed when the function is called, but not during definition.

When a function definition is executed, a new routine is created. The parameters are reserved names in the routine's namespace. The passed arguments are checked for type and bound to the routine's namespace.

The syntax of a function definition is as follows. Routine definitions are conventionally spaced with empty lines for clarity, analogous to the K&R style of formatting.

```
num x (num y, num z):

    return y + z

return x(1, 2) // Returns 3
```

## 5.6. Operator definition

An operator definition defines a user-defined operator.

An operator definition functions identically to a function definition, with the exception that its name must be any unreserved operator. A definition with 1 parameter is interpreted as an unary operator, and a definition with 2 parameters is interpreted as a binary operator.

```
num ++ (num x):

    return x + 1

a: 1
return ++a // Returns 2
```

## 5.7. Event definition

An event definition defines a user-defined event.

The head of the event definition defines the event's name, its return type, and the name and type of the message it receives. The name of the event may be any unreserved name. The body of the event definition is executed whenever a message is sent to the event, but not during definition.

When an event definition is executed, a new routine is created. The parameters defined in its initial are reserved names in the routine's namespace. The passed arguments are checked for type and bound to the routine's namespace, and the initial is executed.

Subsequently, whenever a message is sent to the event, the body of the event definition is executed. The event's namespace is persistent throughout the event's lifetime. The return statement ends the current iteration of an event, but the event remains active and its most recent return value is accessible using the resolution operator. Events process received messages one at a time and preserve the order in which they were received.

```
num increment awaits num x:

    start with num y:

        num z: y
        return y

    num z: z + x
    return z

x <- increment(1)
print(str.cast(*x)) // Prints 1
num b: *(2 -> x) // b = 3
return *(3 -> x) // Returns 6
```

### 5.7.1. Initials

An event definition must be defined with an initial, and it must be the first statement in the definition. An initial is marked by the keyword(s) `start [with]`. It takes at least 0 arguments and executes when the event is called and instantiated, but not afterward. It can be used to set up the namespace of an event before its main body of execution.

The syntax and use of an initial is shown above.

## 5.8. Type definition

A type definition defines a user-defined type.

The head of the type definition defines the type's name and its supertype, if specified; otherwise, the type extends `untyped`. The name of the type may be any unreserved name. The body of the type definition is executed during definition, and also whenever a value is checked for its type. Type operations - functions whose first parameter is the name of the type - are stored in the type definition and are not defined during execution; attempting to call a type operation in its type definition throws an error.

When a value is checked for a user-defined type, the body of the type definition is executed *except* for the type operations. The successful execution of the type definition is considered to be equivalent to a proof that the checked value is of that type; essentially, the execution of the type definition is the type's type check.

```
type a: // Alias of untyped

    null

type b extends int: // Alias of integer

    null

type even extends int:

    constraint:
        even % 2 = 0

    int halve (even): // Type operation

        return even / 2

even a: 2 // Succeeds
print(str.cast(a.halve())) // Prints 1
even b: 1 // Throws error
```

When a value is checked for type, a stack of supertypes is generated, ending with either the first built-in type that the type extends or the known type of the value. The value is checked first for the built-in type or known type and then for every subtype in the stack, ending with the specified type. If the execution of every type routine is successful, the value is of the specified type.

### 5.8.1. Constraints

Constraints are structures used in type definitions that test properties of the execution environment in order to apply constraints on the type. The head is empty, and the body consists of one or more expressions that evaluate to `boolean`. If all of the expressions evaluate to `true`, the type check continues. If any of the expressions evaluate to `false`, the type check fails.

```
constraint:
    x % 2 = 0
    x > 1
    x in y
```

## 5.9. Interface definition

An interface definition defines a user-defined interface.

The head of the interface definition defines the interface's name and its supertype, if specified; otherwise, the type extends `untyped`. The name of the interface may be any unreserved name. The body of the interface definition must be a set of type operations that are compatible with the supertype.

Interfaces can be used to extend types. The type operations defined in the interface become available to that type. The interface must extend a supertype of the target type to be compatible. The syntax for interface definition and use is shown here.

```
interface x extends num:

    num halve (x):

        return x / 2

type even extends int with x:

    constraint:
        even % 2 = 0

even a: 2
return a.halve() // Returns 1
```

# 6. Standard library

This section describes Sophia's standard library. Sophia's base functionality is derived entirely from its built-in types, their type operations, and a few built-in functions that make calls to the underlying architecture. Sophia's built-in operators are not described in this section because they have already been extensively described in 3.2.

Functions are listed with their return type and the types of their (unnamed) parameters. Types are listed with their supertype and alias, if one exists.

## 6.1. Built-in functions

`bool print (string)`

Writes the string to standard output followed by a newline, then returns `true` to indicate success.

`string input (string)`

Writes a string to standard output, reads the user's input from standard input, and returns the input as a string.

`untyped error (string)`

Invokes the error protocol for the current routine. This is done by returning `null`, therefore failing its own type check on purpose. The optional string argument is an error message that can be written to standard error.

## 6.2. Built-in types

### null

The null type represents an absence of data. Null data is represented as `null` in Sophia. This type is not accessible to the user and is not part of Sophia's type system. The value `null` fails all type checks and has no type operations; it is used to indicate an error condition.

### untyped

Base type and the default type that is assumed when a name is bound without a specified type. It has no constraints and only type operations for raw binary values.

### process

`extends untyped`

The type of a bound routine. Values of this type are valid targets for routine operators.

### routine

`extends untyped`

The type of all routines. Values of this type can have processes spawned from them.

### type

`extends routine`

Type type. Values of this type are valid targets for type checking and can define type operations. This is the type of all built-in types and all user-defined types.

`untyped type.cast (untyped)`

Performs a type conversion to the desired type and returns the converted value or throws an error. This operation can only be called on concrete data types that are subtypes of `value` or `sequence`. Attempting to call this operation on unsupported types throws an error.

### interface

`extends routine`

Interface type. Values of this type are valid targets to extend types. Interfaces are final - they cannot be extended.

### operator

`extends routine`

Operator type. Values of this type can be called using operator notation.

### callable

`extends routine`

Callable type. Values of this type can be called using function call syntax.

### event

`extends callable`

Event type. Values of this type can be instanced as events.

### function

`extends callable`

Function type. Values of this type can be instanced as functions

### value

`extends untyped`

Value type. This type represents singular data elements.

### boolean

`extends value (alias: bool)`

Boolean type. Values of this type are valid operands for logical operators.

Sophia has no concept of "truthiness" - conditional statements and logical operators *must* take Booleans or expressions that evaluate to Booleans. Booleans are not interoperable with numbers; conversion is required to use one as the other.

### number

`extends value (alias: num)`

Number type. Values of this type are valid operands for arithmetic operators. Values of this type and all of its subtypes are defined not by their underlying representation but by their mathematical properties.

### integer

`extends number (alias: int)`

Integer type. This type represents the set of integers from negative to positive infinity.

### real

`extends number`

Real type. This type represents the set of rational numbers from negative to positive infinity. The representation of irrational numbers poses some problems, computationally speaking, so this name remains inaccurate for the foreseeable future.

Some operations, such as exponentiation, should return irrational numbers but are unable to do so. In these cases, operations return the nearest floating-point number instead, which is then converted to `real`. Pay attention to the degree of error that this introduces.

### iterable

`extends untyped`

Iterable type. Values of this type support iteration, such as in for statements, but do not necessarily support operations that `sequence` does, such as subscription.

### sequence

`extends iterable`

Sequence type. This type represents sequence data structures. Sequences contain a non-negative number of values. Sequences support subscription, slicing, and iteration.

`integer sequence.length ()`

Returns the length of a sequence as an integer. The indices accessible in a list or string are greater than or equal to the negative of this value and less than this value.

### string

`extends sequence (alias: str)`

String type. This type represents strings as a sequence of values of Unicode code points. The values themselves are not directly accessible; accessing a single character in a string using subscription instead yields another string of length 1.

### list

`extends sequence`

List type. This type represents the list data structure, though because of the immutability of values in Sophia, lists are functionally arrays of variable type.

### record

`extends sequence`

Record type. This type represents the record data structure. Records are ordered by order of insertion. Slicing a record returns another record composed of the nth entries in the original. Iterating over a record yields its keys but not its values.

### slice

`extends sequence`

Slice type. This type represents a range of integers that is lazily evaluated upon iteration. Subscription is performed by calculating the value of the integer at the given position using the slice's indices.

`slice slice.reverse ()`

Returns a slice containing the same numbers in reverse order.

# 7. Implementation

In addition to the language specification already given, Sophia must be accessible and interactive in its implementation language. The user must be able to invoke an instance of the interpreter and capture the return value of the initial module as if by a function call in the implementation language. An instance of the interpreter must only be executable once, in order to prevent problems with uncleared memory.

## 7.1. Python implementation

An example of this requirement is provided using the Python implementation.

```
import sophia

if __name__ == '__main__':
    runtime = sophia.runtime('test.sophia')
    result = runtime.run()
```

In this implementation, Sophia is accessible as an importable Python module. It is necessary to guard any execution of Sophia using `if __name__ == '__main__'` to fulfil the requirement that Python `multiprocessing` has to prevent an infinite import loop.

The Sophia runtime is accessible using the `sophia.runtime` object as an interface. The object takes a file name and a variable number of flags as arguments and returns an instance of the interpreter. The available flags are as follows:
* `debug_namespace` prints the namespace of any executed module upon termination.
* `debug_supervisor` prints all messages sent to the runtime supervisor in order.
* `debug_task` prints the path that the execution loop takes through the parse tree.
* `debug_tree` prints a detailed parse tree of any executed module.
* `profile` prints a program's performance profile.
* `suppress` suppresses error messages.
* `timeout` prints a timeout warning whenever the runtime loop of the interpreter has not received a message in a significant interval of time.

The interpreter is started by calling `runtime.run()`. This method returns the return value of the initial module. It can only be called once; the interpreter ends by closing its task pool, and any subsequent call encounters the closed pool and raises an exception.

## 7.2. Harmonia test suite

The Harmonia test suite is a tool bundled with implementations of Sophia that replicates the specification requirements of this reference. The implementation must pass every test in the test suite to be a valid implementation of Sophia.

The mechanism that runs the test suite uses the implementation hook to test return values from various tests. The mechanism can be any program that correctly implements the test suite, but the test suite is a strictly defined set of Sophia programs.

The tests do not perform the validation in the order of the specification. There are some constructs that must be established to be functional before others. For example, the test suite first tests that the return statement works so that it is able to rely on the implementation hook when performing the rest of the tests.