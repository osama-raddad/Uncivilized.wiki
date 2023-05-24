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

## Tutorial 3: Civilizing a PositiveInteger

Let's create a `PositiveIntegerCivilizer` that transforms a `String` primitive into a `PositiveInteger` object if the `String` can be parsed as a positive integer:

```kotlin
data class PositiveInteger(override val value: Int) : Civilizable<Int>

class PositiveIntegerCivilizer : Civilizer<String, Rule<String>, PositiveInteger>, Rule<String> {
    override fun validate(primitive: String) = primitive.toIntOrNull()?.let { it > 0 } ?: false
    override val variations = listOf(createVariation(::PositiveInteger, allConditions(), this))
}

val civilizer = PositiveIntegerCivilizer()
val primitive = "25"  // this is your primitive value
try {
    val number: PositiveInteger = civilizer of primitive
    println("${number.value} is a valid ${number::class.simpleName}")
} catch (e: IllegalArgumentException) {
    println("Failed to civilize the value: ${e.message}")
}
```

## Tutorial 4: Civilizing a ValidURL

Let's create a `URLCivilizer` that transforms a `String` primitive into a `ValidURL` object if the `String` can be parsed as a valid URL:

```kotlin
import java.net.URL

data class ValidURL(override val value: URL) : Civilizable<URL>

class URLCivilizer : Civilizer<String, Rule<String>, ValidURL>, Rule<String> {
    override fun validate(primitive: String) = runCatching { URL(primitive) }.isSuccess
    override val variations = listOf(createVariation(::ValidURL, allConditions(), this))
}

val urlCivilizer = URLCivilizer()
val urlPrimitive = "https://www.example.com"
try {
    val url: ValidURL = urlCivilizer of urlPrimitive
    println("${url.value} is a valid ${url::class.simpleName}")
} catch (e: IllegalArgumentException) {
    println("Failed to civilize the value: ${e.message}")
}
```

## Tutorial 5: Civilizing an AlphabeticString

Let's create an `AlphabeticStringCivilizer` that transforms a `String` primitive into an `AlphabeticString` object if the `String` only contains alphabetic characters:

```kotlin
data class AlphabeticString(override val value: String) : Civilizable<String>

class AlphabeticStringCivilizer : Civilizer<String, Rule<String>, AlphabeticString>, Rule<String> {
    override fun validate(primitive: String) = primitive.all { it.isLetter() }
    override val variations = listOf(createVariation(::AlphabeticString, allConditions(), this))
}

val alphabeticCivilizer = AlphabeticStringCivilizer()
val primitive = "HelloWorld"  // this is your primitive value
try {
    val string: AlphabeticString = alphabeticCivilizer of primitive
    println("${string.value} is a valid ${string::class.simpleName}")
} catch (e: IllegalArgumentException) {
    println("Failed to civilize the value: ${e.message}")
}
```

## Tutorial 6: Civilizing a DateString

Let's create a `DateStringCivilizer` that transforms a `String` primitive into a `DateString` object if the `String` can be parsed as a date in the format "yyyy-MM-dd":

```kotlin
import java.text.SimpleDateFormat

data class DateString(override val value: String) : Civilizable<String>

class DateStringCivilizer : Civilizer<String, Rule<String>, DateString>, Rule<String> {
    private val dateFormat = SimpleDateFormat("yyyy-MM-dd")

    override fun validate(primitive: String) = runCatching { dateFormat.parse(primitive) }.isSuccess
    override val variations = listOf(createVariation(::DateString, allConditions(), this))
}

val dateCivilizer = DateStringCivilizer()
val datePrimitive = "2023-05-24"  // this is your primitive value
try {
    val date: DateString = dateCivilizer of datePrimitive
    println("${date.value} is a valid ${date::class.simpleName}")
} catch (e: IllegalArgumentException) {
    println("Failed to civilize the value: ${e.message}")
}
```

## Tutorial 7: Civilizing a BinaryString

Let's create a `BinaryStringCivilizer` that transforms a `String` primitive into a `BinaryString` object if the `String` only contains binary digits (0 and 1):

```kotlin
data class BinaryString(override val value: String) : Civilizable<String>

class BinaryStringCivilizer : Civilizer<String, Rule<String>, BinaryString>, Rule<String> {
    override fun validate(primitive: String) = primitive.all { it == '0' || it == '1' }
    override val variations = listOf(createVariation(::BinaryString, allConditions(), this))
}

val binaryCivilizer = BinaryStringCivilizer()
val binaryPrimitive = "101010"  // this is your primitive value
try {
    val binary: BinaryString = binaryCivilizer of binaryPrimitive
    println("${binary.value} is a valid ${binary::class.simpleName}")
} catch (e: IllegalArgumentException) {
    println("Failed to civilize the value: ${e.message}")
}
```

Each of these tutorials showcases the power and flexibility of the Civilizer library. You can define your own rules and conditions to civilize a wide variety of primitive types. The library provides a structured and elegant way to handle and validate primitive data in your Kotlin applications.

Remember to explore the [API Reference](wiki/API-Reference) for a comprehensive view of the library's interfaces and methods. If you encounter any challenges, check out the [FAQ](wiki/FAQ) page for assistance.
