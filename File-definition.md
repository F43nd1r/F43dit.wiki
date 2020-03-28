
# File

Files are interpreted as kotlin script files (`kts`).
Each file has to end with a 

```kotlin
solution {
    ...
}
```

block. Above that block you can insert almost any valid kotlin code.

# Solution
Inside the solution block, you can set a puzzle and solution name
```kotlin
    puzzle = "Hello_World"
    name = "Sample Solution"
```
and you can define parts
```kotlin
    arm(ARM6) {
        number = 1
        position = -7 to -8
        rotation = 0
        size = 1
    }
    glyph(PURIFICATION) {
        position = -6 to -10
        rotation = 0
    }
    io(INPUT) {
        position = 2 to -10
        rotation = 0
    }
    track {
        position = -2 to -11
        positions = listOf(0 to 0, -1 to 0, -2 to 0, -1 to -1)
    }
```
`ArmType`s are 
* `ARM1`
* `ARM2`
* `ARM3`
* `ARM6`
* `PISTON`
* `VAN_BERLOS_WHEEL`

---

`GylphType`s are
* `BONDER`
* `MULTI_BONDER`
* `TRIPLEX_BONDER`
* `UNBONDER`, `CALCIFICATION`
* `DUPLICATION`
* `PROJECTION`
* `PURIFICATION`
* `ANIMISMUS`
* `DISPOSAL`
* `UNIFICATION`
* `DISPERSION`
* `EQUILIBRIUM`

---

`IOType`s are
* INPUT
* OUTPUT
* INFINITE

and lastly, you can define your tape:
## Tape

```kotlin
    tape {
        ...
    }
```

A tape is made of steps, which you can define like this:
```kotlin
        step {
            arm(1).grab()
            arm(2).drop()
        }
```
Or if you want to define multiple steps for one arm:
```kotlin
        sequence(1) {
            grab()
            rotateClockwise()
            drop()
            rotateCounterClockwise()
        }
```
### Parallelism
You can also combine multiple tapes:
```kotlin
        start {
            sequence(1) {
                grab()
                rotateClockwise()
                drop()
                rotateCounterClockwise()
            }
        }
        start {
            sequence(1) {
                wait(2)
                grab()
                rotateClockwise()
                drop()
                rotateCounterClockwise()
            }
        }
```
After starting some tapes like that, you'll probably want to wait until they're done before adding more steps.
There are several options.
* wait until all tapes are done
```kotlin
        waitComplete()
```
* wait until all tapes are almost done (which means the next operations will overlap a bit with the current tapes)
```kotlin
        waitAlmostComplete(5)
```
* wait until a specific tape is done

```kotlin
        val importantTape = start {
            sequence(1) {
                wait(2)
                grab()
                rotateClockwise()
                drop()
                rotateCounterClockwise()
            }
        }
        waitCompleteOn(importantTape)
```
* wait until a specific tape is almost done

```kotlin
        val importantTape = start {
            sequence(1) {
                ...
            }
        }
        waitAlmostCompleteOn(importantTape, 3)
```

There is also a shorthand for starting lots of tapes and then waiting for them to finish:

```kotlin
        parallel( {
            sequence(1) {
                wait(2)
                grab()
                rotateClockwise()
                drop()
                rotateCounterClockwise()
            }
        }, {
            sequence(3) {
                ...
            }
        }, {
                ...
        })
```

It also supports overlap:
```kotlin
        parallel(7,  {
            sequence(1) {
                ...
            }
        }, {
                ...
        })
```

### Arms
All ingame actions are available on arms, with shorthands for most:
```kotlin
    rotateClockwise()
    rc() = rotateClockwise()
    rotateCounterClockwise()
    rcc() = rotateCounterClockwise()
    extend()
    e() = extend()
    retract()
    r() = retract()
    grab()
    g() = grab()
    drop()
    d() = drop()
    pivotClockwise()
    pc() = pivotClockwise()
    pivotCounterClockwise()
    pcc() = pivotCounterClockwise()
    forward()
    f() = forward()
    back()
    b() = back()
    wait() // this equals an empty spot in game
    wait(steps) // wait mutliple steps
    extendTape() // clock symbol in game
    reset() // note that reset and repeat don't work well with parallelism
    repeat() // see above
```

# Tips and Tricks
## Extension functions
(Define all functions __above__ the `solution` block)

You can define your own low level shorthands
```kotlin
fun ArmRepresentation.grcd() {
     grab()
     rotateClockwise()
     drop()
}
```
Or full blown complex functions
```kotlin
fun Tape.moveAllTheAtomsOverThere() {
    parallel({
            \\long tape
        }, {
            \\more long tapes
        })
}
```

Arguments and conditionals could also be helpful

```kotlin
fun Tape.doThings(isLastOutput: Boolean) {
    //common tape
    if(isLastOuput) {
        //special-casing for last output
    } else {
        //normal output
    }
    //more common tape
}
```

## Useful kotlin features
Hate repeating yourself? Let the script do it for you
```kotlin
        sequence(1) {
            repeat(6) {
                grab()
                rotateClockwise()
                drop()
            }
        }
```