# edn Spec

**edn** is an extensible data notation. A superset of **edn** is used by Clojure to represent programs, and it is used by Datomic and other applications as a data transfer format. This spec describes **edn** in isolation from those and other specific use cases, to help facilitate implementation of readers and writers in other languages, and for other uses.

Currently this specification is casual, as we gather feedback from implementors. A more rigorous e.g. BNF will follow.

**edn** supports a rich set of built-in types, and the definition of extension types in terms of the others.

## Built in types

### nil

The symbol `nil` represents nil, null or nothing.

### booleans

The symbols `true` and `false` should be mapped to booleans.

### strings

Strings are enclosed in `"double quotes"`. May span multiple lines. Standard C/Java escape characters `(\t \r \n)` are supported.

### characters

Characters are preceded by a backslash: `\c`. `\newline`, `\space` and `\tab` yield the corresponding characters.

### symbols

Symbols are used to represent identifiers, and should map to something other than strings, if possible.

Symbols begin with a non-numeric character and can contain alphanumeric characters and `. * + ! - _ ?`. If `-` or `.` are the first character, the second character must be non-numeric. Additionally, `: #` are allowed as constituent characters in symbols but not as the first character. 

`/` has special meaning in symbols. It can be used once only in the middle of a symbol to separate the _prefix_ (often a namespace) from the _name_, e.g. `my-namespace/foo`. `/` by itself is a legal symbol.

### keywords

Keywords are identifiers that typically designate themselves. They are semantically akin to enumeration values. Keywords follow the rules of symbols, except they can (and must) begin with a colon, e.g. `:fred` or `:my/fred`. If the target platform does not have a keyword type distinct from a symbol type, the same type can be used without conflict, since the mandatory leading `:` of keywords is disallowed for symbols..

### integers

Integers consist of the digits `0` - `9`, optionally prefixed by `-` to indicate a negative number. An integer can have a trailing `N` to indicate that arbitrary precision is desired.

### floating point numbers

64-bit (double) precision is expected.

    floating-point-number
      int frac
      int exp
      int frac exp
    int
      digit
      1-9 digits 
      - digit
      - 1-9 digits
    frac
      . digits
    exp
      ex digits
    digits
      digit
      digit digits
    ex
      e
      e+
      e-
      E
      E+
      E-

### lists
Semantically, a sequence of values. 
* vectors
* maps
* sets 


