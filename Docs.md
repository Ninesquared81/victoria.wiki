This is the main language documentation for Victoria.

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

- `\d{` _NNN&hellip;_ `}` &ndash; decimal Unicode value _NNN&hellip;_ (0&ndash;1&thinsp;114&thinsp;111)

- `\o` _NNN_ &ndash; three digit octal Unicode/ASCII value _NNN_ (0&ndash;177<sub>8</sub>)

- `\o{` _NNN&hellip;_ `}` &ndash; octal Unicode value _NNN&hellip;_<sub>8</sub>
(0&ndash;4&thinsp;177&thinsp;777<sub>8</sub>)

- `\x` _NN_ &ndash; two digit hexadecimal Unicode/ASCII value _NN_<sub>16</sub> (0&ndash;7F<sub>16</sub>)

- `\x{` _NNN&hellip;_ `}` &ndash; hexadecimal Unicode value _NNN&hellip;_<sub>16</sub>
(0&ndash;10&thinsp;FFFF<sub>16</sub>)

# Variables and Bindings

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
