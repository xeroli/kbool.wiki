# KBool

## Summary

Do you know that? You have to debug a running application to understand why some function is currently not available - or behaves the way it behaves?
And during debugging, the conditions to be evaluated are so complex that you have to analyze individual parts of the expression to understand the resulting value.

KBool simplifies this process by always supplying a minimum set of partial expressions with their values that are responsible for the overall result.
## Tutorial

The basis of **KBool** is the class `Bool`. 

A `Bool` represents a boolean value, like a `Boolean`, but extended by a few features.
### Creation

A simple `Bool` is created in the following way:
```kotlin
// converted from a Boolean
val converted : Bool = aBoolean.asBool()
val myTrue = true.asBool()
val myFalse = false.asBool()

// by the factory method Bool.of()
val isVariableNull = Bool.of(aVariable == null)
val isFemaleAdult = (person.gender == FEMALE and person.age >= 18) // at least in germany ;-)
```
Instances created in this way have the disadvantage to be already evaluated after creation. This is not always useful and
prevents a short-circuit evaluation. To avoid a direct evaluation, the `Bool` may also be created via lambda expression:
```kotlin
var a: String? = null

val isNull = Bool.of { a == null }
val longEnough = Bool.of { a!!.length > 7 } // would currently throw NPE during evaluation
```
### Naming

As with `Boolean`, you can build boolean expressions using `and`, `or`, `xor` and `not` (`!` for short).
All instances of `Bool` appearing in such an expression may potentionally be displayed in the list of "causes".
To be sure, this list is human readable, the relevant partial expressions should be named.
```kotlin
val smallInt = (i < 10).asBool("Is 'i' less than 10?")
isNull.named("Is 'a' null?")
longEnough.named("Is length of 'a' greater than 7?")

val notNullAndLongEnough = !isNull and longEnough
```
### Evaluation

There are 3 functions to get the boolean value:
```kotlin
notNullAndLongEnough.booleanValue() // -> false

// and for better reading as Extension-Functions of Bool:
notNullAndLongEnough.isTrue()   // -> false
notNullAndLongEnough.isFalse()  // -> true
```
### The cause

Let's have a look at the cause of `notNullAndLongEnough` beeing `false`:
```kotlin
notNullAndLongEnough.getCause() // -> "'Is 'a' null?' - true"
```
We see, `notNullAndLongEnough` evaluates to `false` because `Is 'a' null?` evaluates to `true`. What happens if we change the value of `a`. 
```kotlin
a = "Hello"

notNullAndLongEnough.booleanValue() // -> false
notNullAndLongEnough.getCause()     // -> "'Is length of 'a' greater than 7?' - false"

a = "Hello World"

notNullAndLongEnough.booleanValue() // -> true
notNullAndLongEnough.getCause()     // -> "'Is 'a' null?' - false, 'Is length of 'a' greater than 7?' - true"
```
To adjust the resulting Sting of getCause() the function provides 2 parameters. You can change the separator (default is ", ") and you can format the output of a single entry by passing a lambda.

So, for example:
```kotlin
println(notNullAndLongEnough.getCause("\n\n") { k, v -> "Question: $k\nAnswer: ${if (v) "yes" else "no"}" })
```
results in:
```
Question: Is 'a' null?
Answer: no

Question: Is length of 'a' greater than 7?
Answer: yes
```