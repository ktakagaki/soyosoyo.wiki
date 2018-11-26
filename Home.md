Welcome to the soyosoyo wiki!

Generally:
+ syntax tailored for scientific computing, inspired by Mathematica
  - especially with good option handling
  - extensive error checking and informative error messages, to facilitate REPL programming
  - no initial plan for sparse objects and streams, but syntax design should take into account
  - to simplify Java access and optimization, vectors/matrices of each type will be declared in separate classes, not generically. Active interconversion is rare in scientific computing
+ focus on immutable programming, but have mutable objects for core, performance-critical and big data functions
+ clear syntactical differentiation between immutable/mutable matrix and collections
  (+ - * /...     += -= *= /=... )
+ all symbolic syntax has typed equivalent (for java compatibility, especially)
  (   x.addTo( y )  x += y )
+ ability to dig into source code within package, and optimize each operation 
  (core dependencies at 1st level will be copied as code instead of maven imported)
+ java compatible but also possible to use scala niceties

Programming:
+ performant, with transparent use of java primitives and underlying compiled classes
+ core classes in java (not Scala) with while loops and Array/ArrayBuffer backing to simplify primitive use and optimization
+ minimize generics and other smartness
+ focus on double, int/long, Complex
  (secondary focus with partial support on float/short for memory purposes for basic operations, binary, 
+ multiple wrapper representations best suited for specific backend libraries, accessible via common API
  (for example, Array[Double]( re0, im0, re1, im1, ... ) internal representation for libraries taking this complex input format)
+ smart use/conversion of these multiple wrapper representations based on recent use history
+ ability to use Array[T] and scala.Seq[T] for all main operations

Breeze, but:
+ simpler code (expecially with implicits and inference)
+ more java compatible
+ cleaner syntax

Scipy, but:
+ java compatible
+ cleaner syntax
+ more performant

Backends:
= complex and large number types: ?spire
= ?deeplearning4J / nd4j for matrices

