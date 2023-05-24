## Tutorials

Welcome to the Tutorials section of the Civilizer library. Here, you will find a series of hands-on examples and walkthroughs designed to help you understand the key concepts and usage patterns of the library.

### Tutorial 1: Civilizing a RealNumber

Let's start with the basic example of using the RealNumberCivilizer. The aim is to take a `String` primitive and transform it into a `RealNumber` object:

```kotlin
val civilizer = RealNumberCivilizer()
val primitive = "3.1415"  // this is your primitive value
try {
    val number: RealNumber = civilizer of primitive
    println("${number.value} is a ${number::class.simpleName}")
} catch (e: IllegalArgumentException) {
    println("Failed to civilize the value: ${e.message}")
}
```

In this example, if the `String` can be parsed as a `Double`, the Civilizer will transform it into a `RealNumber` object. If not, an `IllegalArgumentException` will be thrown.

### Tutorial 2: Custom Civilizer

The real power of the Civilizer library is its extensibility. You can easily define your own civilizers for different types of data. Let's consider an example where we create a `EmailCivilizer` that transforms a `String` primitive into an `Email` object:

```kotlin
// Define Email data class
data class Email(override val value: String) : Civilizable<String>

// Define EmailCivilizer
class EmailCivilizer : Civilizer<String, Rule<String>, Email>, Rule<String> {
    override fun validate(primitive: String) = primitive.contains("@") // Simple validation
    override val variations = listOf(createVariation(::Email, allConditions(), this))
}

val emailCivilizer = EmailCivilizer()
val emailPrimitive = "user@example.com"
try {
    val email: Email = emailCivilizer of emailPrimitive
    println("${email.value} is a valid ${email::class.simpleName}")
} catch (e: IllegalArgumentException) {
    println("Failed to civilize the value: ${e.message}")
}
```

Here, if the `String` contains an "@" symbol, it's considered a valid email and is transformed into an `Email` object.

Remember to explore the [API Reference](wiki/API-Reference) for a comprehensive view of the library's interfaces and methods. If you encounter any challenges, check out the [FAQ](wiki/FAQ) page for assistance.
