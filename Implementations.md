## Recommended Implementations

What is a recommended implementation?

To be recommended, a implementation MUST parse any valid EDN and follow EDN specifications for how to handle tagged elements. Unless an implementation is for a specific use, like `ring-edn`, a recommended implementation SHOULD emit any data as EDN. Parsing and emitting SHOULD be transitive: if EDN is read in, and then the results are written back up, the resulting EDN should produce equivalent data. Some leniency is currently accepted for symbolic types, as well as lists vs vectors, but should become more strict as EDN matures.

If your implementation meets these guidelines, please feel free to recommend it.

* Clojure:
  * [clojure.edn](https://clojure.github.io/clojure/clojure.edn-api.html) (built-in)
  * [fogus/ring-edn](https://github.com/fogus/ring-edn)
  * [clojure/tools.reader](https://github.com/clojure/tools.reader)
* Ruby: [relevance/edn-ruby](https://github.com/relevance/edn-ruby)
  * Optimized [Ragel](http://www.colm.net/open-source/ragel/)-based parser gem plugin for `edn-ruby`: [edporras/edn_turbo](https://github.com/edporras/edn_turbo)
* Go: [go-edn/edn](https://github.com/go-edn/edn)
* C++: [shaunxcode/edn-cpp](https://github.com/shaunxcode/edn-cpp)
* Javascript: [shaunxcode/jsedn](https://github.com/shaunxcode/jsedn)
* Java: [bpsm/edn-java](https://github.com/bpsm/edn-java)
* CLR: [edn-format/edn-dot-net](https://github.com/edn-format/edn-dot-net)
* ObjC: 
  * [scramjet/mpedn](https://github.com/scramjet/mpedn)
  * [benmosher/edn-objc](https://github.com/benmosher/edn-objc)
* Python: 
  * [swaroopch/edn_format](https://github.com/swaroopch/edn_format)

## Other Implementations

* C: [brandonbloom/libclj](https://github.com/brandonbloom/libclj)
* Ruby: [meh/ruby-clj](https://github.com/meh/ruby-clj)
* Python:
  * [sunng87/pyclj](https://github.com/sunng87/pyclj) (only for Python 2)
  * [gns24/pydatomic](https://github.com/gns24/pydatomic)
* Amotoen: [potentially-done peg grammar](https://github.com/richard-lyman/amotoen/wiki/edn)
* Javascript: [jsedn](https://github.com/shaunxcode/jsedn)
* Chicken Scheme: [zilti/edn](https://gitea.lyrion.ch/zilti/edn)
* Chibi Scheme (reader only): [edw/scheme-edn](https://github.com/edw/scheme-edn)
* Erlang:
  * [marianoguerra/erldn](https://github.com/marianoguerra/erldn)
  * [seancribbs/edn-erlang](https://github.com/seancribbs/edn-erlang)
* Haskell: [http://hackage.haskell.org/package/hedn](http://hackage.haskell.org/package/hedn)
* PHP: [igorw/edn](https://github.com/igorw/edn)
* Scala:
  * [edn-scala](https://github.com/martintrojer/edn-scala)
  * [scaledn](https://github.com/mandubian/scaledn) parser (runtime+compiletime) & validator & serializer from/to Scala + heterogenous typed structures (Hlist, caseclasses, tuples) + macros
* Rust: 
  * [utkarshkukreti/edn.rs](https://github.com/utkarshkukreti/edn.rs)
  * [naomijub/edn-rs](https://github.com/naomijub/edn-rs)
* Elm: [robx/elm-edn](http://package.elm-lang.org/packages/robx/elm-edn/latest) ([github](https://github.com/robx/elm-edn))
* Common Lisp (read-only, doesn't support emitting EDN): [fiddlerwoaroof/cl-edn](https://github.com/fiddlerwoaroof/cl-edn)
* Emacs Lisp: [expez/edn.el](https://github.com/expez/edn.el/blob/master/README.md)
* TypeScript: [jorinvo/edn-data](https://github.com/jorinvo/edn-data)