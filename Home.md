Welcome to the soyosoyo wiki!

Generally:
+ better syntax for scientific computing, inspired by Mathematica
  (especially with good option handling)
  (no initial plan for sparse objects and streams, but syntax design should take into account)
  (vectors/matrices of each type will be declared in separate classes, not generically, active interconversion is rare)
+ focus on immutable programming, but allowing for mutable for core, performance-critical functions
+ clear syntactical differentiation between immutable/mutable matrix and collections
  (+ - * /...     += -= *= /=... )
+ all symbolic syntax has typed equivalent (for java compatibility, especially)
  (   x.addTo( y )
+ ability to dig into source and optimize for each operation (core dependencies at 1st level copied as code)
+ java compatible but also with scala niceties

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

