# edn Spec

**edn** is an extensible data notation. A superset of **edn** is used by Clojure to represent programs, and it is used by Datomic and other applications as a data transfer format. This spec describes **edn** in isolation from those and other specific use cases, to help facilitate implementation of readers and writers in other languages, and for other uses.

Currently this specification is casual, as we gather feedback from implementors. A more rigorous e.g. BNF will follow.

**edn** supports a rich set of built-in types, and the definition of extension types in terms of the others.

## Built in types

* nil
* booleans
* strings
* characters
* symbols
* keywords
* integers
* ratios (of integers)
* floating point numbers
* lists
* vectors
* maps
* sets 


