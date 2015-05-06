While HPPC is not strictly modeled after Java Collections Framework (JCF), we did try to make the APIs look similar enough for comfortable use. The following data structures are present in the library:

* array-backed lists,
* array-backed stacks,
* array-backed deques,
* hash sets (and scatter sets),
* hash maps (and scatter maps).

The [JavaDocs of each release](https://github.com/carrotsearch/hppc/releases) contain a nice overview of these, but in general all HPPC classes come in two flavors: one for (almost) every primitive type and one for Objects (with a generic type). 

Technically, the classes for primitives are automatically generated from the same template as the one for generics. For example, the list template [KTypeArrayList](https://github.com/carrotsearch/hppc/blob/master/hppc/src/main/templates/com/carrotsearch/hppc/KTypeArrayList.java) generates the following (and other) classes:

* [ObjectArrayList](http://carrotsearch.github.io/hppc/releases/0.7.0/api/com/carrotsearch/hppc/ObjectArrayList.html)
* [IntArrayList](http://carrotsearch.github.io/hppc/releases/0.7.0/api/com/carrotsearch/hppc/IntArrayList.html)
* [ByteArrayList](http://carrotsearch.github.io/hppc/releases/0.7.0/api/com/carrotsearch/hppc/ByteArrayList.html)

Not every combination makes sense and these are omitted (a list of booleans is technically identically a byte list; probably better represented by a bitset).

There is a diagram of classes and interfaces included in the JavaDocs of each release. See the [[class diagram|HPPC-Class-Diagram]] for the current structure on the master branch.

There are two flavors of associative containers: scatter and hash (sets and maps), the difference is [[explained here|Scatter-Or-Hash]] (and is important).