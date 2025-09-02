This is the main language documentation for Victoria.

> [!WARNING]
> This page is currently under construction, so is incomplete.

# Hello, World!

The following is a basic Hello World program in Victoria:

    external func printf(fmt: c_string, ..!) -> i32

    func main() {
        printf(c"Hello, World!\n")
    }

Let's step through it.

1. `external func printf(fmt: c_string, ..!) -> int`. This is an external function declaration.
In fact, we are declaring the C standard library function `printf()`. Unlike in C, we _need_ to
give each parameter a name even in function declarations. Additionally, the `..!` at the end
of the parameter list marks the function as C-style variadic, allowing us to pass a variable
number of arguments to it. Finally, the `-> i32` is the return type. Since most C compilers
treat `int` as 32 bits, we have marked the return type as an `i32`. This is, of course, not
portable, but it's the best we can do (for now).

2. `func main() {` &hellip; `}`. This is our main function, the entry point to our program.
In Victoria, the main function has no return value (it has unit return). Since we do not need
to take command line arguments, we have no parameters. If we did want to take command line
arguments, we can take them as the first (and only) parameter of `main()`.

3. `printf(c"Hello, World!\n")`. Here we call the external function `printf()`. The string
we pass has a prefix of `c`. This marks it as a C string (pointer to C `char`), rather than
a Victoria string (pointer and length).

# Basic Syntax

## Comments

Comments are introduced by a hash symbol (`#`) and run to the end of the line.

## Literals

Integer literals may are composed of digits and digit separators (the `_` character). Unprefixed
integer literals are decimal. Other bases are allowed and indicated by a prefix: `0b` for binary, `0o`
for octal and `0x` for hexadecimal. Leading zeroes are allowed in unprefixed literals. Unlike in C, a
leading zero does not change the base to octal.

Integer literals do _not_ include a suffix for the type. Instead, the type is inferred from the context
the literal is used in, and defaults to `int` (pointer-width integer) if no type could be inferred.

### Examples

- `42` is the integer forty-two.

- `0xff` is the integer two hundred and fifty-five, expressed in hexadecimal.

- `020` is the integer twenty.

- `0b0100_0001` is the integer sixty-five, which is the ASCII encoding of the letter "A".

## Idenitifers

Any sequence of letters, decimal digits and underscores not starting with a digits is a valid identifier.
Certain identifiers are reserved as [keywords](#list-of-keywords).

## Strings

String literals are a sequence of chaacters enclosed in double quotes `"`&hellip;`"`. Escape sequences start
with a backslash.

### Escape squences

- `\0`&ndash;`\9` &ndash; single-digit ASCII value 0&ndash;9

- `\a` &ndash; bell (BEL)

- `\b` &ndash; backspace (BS)

- `\e` &ndash; escape (ESC)

- `\n` &ndash; linefeed

- `\r` &ndash; carriage return

- `\t` &ndash; horizontal tab

- `\v` &ndash; vertical tab (VT)

- `\\` &ndash; backslash

- `\"` &ndash; double quote

- `\'` &ndash; single quote

> [!NOTE]
> The following escape sequences are not allowed in rVic.

- `\d{` _NNN&hellip;_ `}` &ndash; decimal Unicode value _NNN&hellip;_
(0&ndash;1&thinsp;114&thinsp;111)

- `\o` _NNN_ &ndash; three digit octal Unicode/ASCII value _NNN_
(0&ndash;177<sub>8</sub>)

- `\o{` _NNN&hellip;_ `}` &ndash; octal Unicode value _NNN&hellip;_<sub>8</sub>
(0&ndash;4&thinsp;177&thinsp;777<sub>8</sub>)

- `\x` _NN_ &ndash; two digit hexadecimal Unicode/ASCII value _NN_<sub>16</sub>
(0&ndash;7F<sub>16</sub>)

- `\x{` _NNN&hellip;_ `}` &ndash; hexadecimal Unicode value _NNN&hellip;_<sub>16</sub>
(0&ndash;10&thinsp;FFFF<sub>16</sub>)

# Variables and Bindings

## Declaration

Mutable variables (vars) are defined with the syntax:

| Declaration                         | Meaning                                  |
|-------------------------------------|------------------------------------------|
| `var` _name_ `:=` _value_           | definition with inferred type            |
| `var` _name_ `:` _type_ `=` _value_ | definition with explicit type            |
| `var` _name_ `:` _type_             | declaration with default initialistation |

Immutable values (vals) are defined with the syntax:

| Declaration                         | Meaning                       |
|-------------------------------------|-------------------------------|
| `val` _name_ `:=` _value_           | definition with inferred type |
| `val` _name_ `:` _type_ `=` _value_ | definition with explicit type |

Note that an initial value is always required for vals.

Compile time constants (consts) are definied with the syntax:

| Declaration                           | Meaning                       |
|---------------------------------------|-------------------------------|
| `const` _name_ `:=` _value_           | definition with inferred type |
| `const` _name_ `:` _type_ `=` _value_ | definition with explicit type |

## Usage

Mutable variables may be assigned to using the assignment operator

_name_ `:=` _value_

All three types of binding are scoped to the block in which they are defined. Additionally,
vars and vals may have their address taken. Consts have no runtime address, so they cannot have
their address taken.

> [!NOTE]
> `type_of()` is not supported in the current version of rVic.

Expressions containing only consts, literals or `type_of()` are called compile time constant
expressions. The initial value of a const must itself be a compile time constant expression.

# Functions

Functions declarations and definitions have the following syntax:

| Declaration | Meaning |
|-|-|
| `func` _name_ `(` _param&hellip;_ `)` -> _type_ | declaration with specified return type |
| `func` _name_ `(` _param&hellip;_ `)` | declaration with unit return |
| `func` _name_ `(` _param&hellip;_ `)` -> _type_ `{` _body&hellip;_ `}` | definition with specified return type |
| `func` _name_ `(` _param&hellip;_ `)` `{` _body&hellip;_ `}` | definition with unit return |

Where _param_ has the syntax

_name_ `:` _type_

External functions can be declared (not defined) either by prefixing the declaration with the
`external` keyword or placing the declaration in an `external` block. Multiple external
declarations may be placed in the same `external` block.

# Appendix

## List of keywords

The following identifiers are reserved as keywords:

- `and`

- `as`

- `bool`

- `c_string`

- `complex32_32`

- `complex64_64`

- `const`

- `else`

- `enum`

- `external`

- `f32`

- `f64`

- `false`

- `for`

- `func`

- `i8`

- `i16`

- `i32`

- `i64`

- `if`

- `int`

- `loop`

- `module`

- `mut`

- `null`

- `or`

- `out`

- `package`

- `record`

- `return`

- `string`

- `then`

- `to`

- `true`

- `type`

- `u8`

- `u16`

- `u32`

- `u64`

- `uint`

- `uninit`

- `union`

- `val`

- `var`

- `when`

- `while`
