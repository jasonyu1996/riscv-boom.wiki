Chisel & Scala notes

# Clock

## Multi-clock

```scala
import chisel3.experimental.{withClock, withReset, withClockAndReset}

class ClockExamples extends Module {
  val io = IO(new Bundle {
    val in = Input(UInt(10.W))
    val alternateReset    = Input(Bool())
    val alternateClock    = Input(Clock())
    val outImplicit       = Output(UInt())
    val outAlternateReset = Output(UInt())
    val outAlternateClock = Output(UInt())
    val outAlternateBoth  = Output(UInt())
  })

  val imp = RegInit(0.U(10.W))
  imp := io.in
  io.outImplicit := imp

  withReset(io.alternateReset) {
    // everything in this scope with have alternateReset as the reset
    val altRst = RegInit(0.U(10.W))
    altRst := io.in
    io.outAlternateReset := altRst
  }

  withClock(io.alternateClock) {
    val altClk = RegInit(0.U(10.W))
    altClk := io.in
    io.outAlternateClock := altClk
  }

  withClockAndReset(io.alternateClock, io.alternateReset) {
    val alt = RegInit(0.U(10.W))
    alt := io.in
    io.outAlternateBoth := alt
  }
}
```

## Collections

* `Vec` should only be used in situations where ordinary Scala collections won't work.
  * `val consts = Input(Vec(length, UInt(8.W)))`
  * Common cases:
    * Collection of elements in a Bundle that will be used as IO
    * Index used to access the elements is part of hardware
* `VecInit`: `RegInit(VecInit(Seq.fill(32)(0.U(32.W))))`

## Library

* `Decoupled`: provides ready-valid IO useful for arbitration

  ```scala
  val io = IO(new Bundle {
    val in = Flipped(Vec(2, Decoupled(UInt(8.W))))
    val out = Decoupled(UInt(8.W))
  })
  ```

* `chisel3.Data` is the base class for Chisel hardware data types including `UInt`, `SInt`, `Vec`, `Bundle`
  * `Bits`: includes `UInt`, `SInt`
    * Some operations (such as +) are only defined for subtypes of `Bits`
    * 

# Scala

* Option[] (Some and None) similar to those in Rust (avoiding using some special value of a type to represent values out of range)

* Zero-width wires allowed (always zero)

* Traits, similar to those in Rust

  * a class can inherit from multiple traits: `class MyClass extends HasTrait1 with HasTrait2 with HasTrait3 ...`
  * a trait cannot have constructor parameters

* Companion objects

  * Use cases: similar to static methods/variables in Java

    * to contain constants related to the class

    * to execute code before/after the class constructor

      * `.apply()` factory method is called for `ObjectName()` 

      * `.unapply()` is used to convert an object into a tuple of parameters. It would be called in `match`

        ```scala
        class Boat(val name: String, val length: Int)
        object Boat {
            def unapply(b: Boat): Option[(String, Int)] = Some((b.name, b.length))
            def apply(name: String, length: Int): Boat = new Boat(name, length)
        }
        
        def getSmallBoats(seq: Seq[Boat]): Seq[Boat] = seq.filter { b =>
            b match {
                case Boat(_, length) if length < 60 => true
                case Boat(_, _) => false
            }
        }
        
        val boats = Seq(Boat("Santa Maria", 62), Boat("Pinta", 56), Boat("Nina", 50))
        println(getSmallBoats(boats).map(_.name).mkString(" and ") + " are small boats!")
        ```

        

    * to create multiple constructors for a class

* Case classes: `unapply()` automatically created

  ```scala
  class Nail(length: Int) // Regular class
  val nail = new Nail(10) // Requires the `new` keyword
  // println(nail.length) // Illegal! Class constructor parameters are not by default externally visible
  
  class Screw(val threadSpace: Int) // By using the `val` keyword, threadSpace is now externally visible
  val screw = new Screw(2)          // Requires the `new` keyword
  println(screw.threadSpace)
  
  case class Staple(isClosed: Boolean) // Case class constructor parameters are, by default, externally visible
  val staple = Staple(false)           // No `new` keyword required
  println(staple.isClosed)
  ```

* `PartialFunction[,]` is a function that only defines the output for a subset of the input

  ```scala
  val partialFunc2: PartialFunction[Int, String] = {
    case i if (i + 2) % 3 == 0 => "Something else"
  }
  ```

  * Can be combined using the `orElse` method: `val partialFunc3 = partialFunc1 orElse partialFunc2`

* Type generics: 

  * `T <: Data : Ring`: `T` is a subtype of `Data` and is also a `Ring` (with `+` and `*` defined)

    