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

## Advanced Tutorial 1: Using Generics

In this tutorial, we're going to look at a generic Civilizer. This can be useful when you want to use the same set of rules for multiple types.

```kotlin
// We'll make a Civilizable that takes any type T
interface AnyCivilizable<T>: Civilizable<T>

// And we'll create a Rule that checks if a value is less than a maximum value
class LessThanRule<T: Comparable<T>>(private val max: T): Rule<T> {
    override fun validate(primitive: T): Boolean = primitive < max
}

// Then we can create a Civilizer that uses these
class LessThanCivilizer<T: Comparable<T>>(max: T): Civilizer<T, LessThanRule<T>, AnyCivilizable<T>>, Rule<T> by LessThanRule(max) {
    override val variations = listOf(createVariation({ AnyCivilizable(it) }, allConditions(), this))
}

// We can use this with any type that is Comparable
val intCivilizer = LessThanCivilizer(10)
val stringCivilizer = LessThanCivilizer("10")

println(intCivilizer of 5)  // Success
println(stringCivilizer of "5")  // Success
```

## Advanced Tutorial 2: Combining Civilizers

In this tutorial, we'll look at how you can combine Civilizers to create more complex validation rules.

```kotlin
// We'll create a new Rule that validates if a number is even
class EvenRule: Rule<Int> {
    override fun validate(primitive: Int): Boolean = primitive % 2 == 0
}

// And we'll create a new Civilizer that checks if a number is even
class EvenCivilizer: Civilizer<Int, EvenRule, AnyCivilizable<Int>>, Rule<Int> by EvenRule() {
    override val variations = listOf(createVariation({ AnyCivilizable(it) }, allConditions(), this))
}

// Now we can combine our two Civilizers
class LessThanAndEvenCivilizer(max: Int): Civilizer<Int, Rule<Int>, AnyCivilizable<Int>> {
    private val lessThanCivilizer = LessThanCivilizer(max)
    private val evenCivilizer = EvenCivilizer()

    override val variations = listOf(
        createVariation({ AnyCivilizable(it) }, allConditions(), lessThanCivilizer, evenCivilizer)
    )
}

// And we can use this new Civilizer to check if a number is less than a maximum value and also even
val combinedCivilizer = LessThanAndEvenCivilizer(10)

println(combinedCivilizer of 5)  // Failure
println(combinedCivilizer of 6)  // Success
```

## Advanced Tutorial 3: Civilizing Complex Objects

In this tutorial, we'll create a Civilizer that civilizes complex objects.

```kotlin
// We'll start by defining a data class
data class Person(val name: String, val age: Int)

// Then we'll define a Civilizable version of our data class
data class CivilizedPerson(override val value: Person): Civilizable<Person>

// We'll need to create a Rule to validate our Person objects
class PersonRule: Rule<Person> {
    override fun validate(primitive: Person): Boolean = primitive.age >= 18
}

// And we'll create a Civilizer that uses this rule
class PersonCivilizer: Civilizer<Person, PersonRule, CivilizedPerson>, Rule<Person> by PersonRule() {
    override val variations = listOf(createVariation({ CivilizedPerson(it) }, allConditions(), this))
}

// Now we can use this Civilizer to check if a Person object is

 valid
val personCivilizer = PersonCivilizer()

println(personCivilizer of Person("John Doe", 17))  // Failure
println(personCivilizer of Person("John Doe", 18))  // Success
```

## Advanced Tutorial 4: Using the Builder Pattern with Civilizers

In this tutorial, we'll see how to use the builder pattern to create complex Civilizer objects.

```kotlin
// We'll create a new Rule that checks if a value is not null
class NotNullRule<T>: Rule<T?> {
    override fun validate(primitive: T?): Boolean = primitive != null
}

// We'll start by creating a Builder for our Civilizer
class CivilizerBuilder<T: Any?> {
    private val rules = mutableListOf<Rule<T>>()

    // This method lets us add rules to our Civilizer
    fun addRule(rule: Rule<T>): CivilizerBuilder<T> {
        rules.add(rule)
        return this
    }

    // This method lets us build our Civilizer
    fun build(): Civilizer<T?, Rule<T?>, AnyCivilizable<T?>> {
        return object: Civilizer<T?, Rule<T?>, AnyCivilizable<T?>> {
            override val variations = rules.map { rule ->
                createVariation({ AnyCivilizable(it) }, allConditions(), rule)
            }
        }
    }
}

// Now we can use our builder to create a complex Civilizer
val complexCivilizer = CivilizerBuilder<String?>()
    .addRule(NotNullRule())
    .build()

println(complexCivilizer of null)  // Failure
println(complexCivilizer of "Not null")  // Success
```

## Advanced Tutorial 5: Customizing the Civilizer Response

In this tutorial, we'll see how we can customize the response of a Civilizer to give more detailed error messages.

```kotlin
// We'll create a new Rule that checks if a value is not null, and gives a custom error message if it fails
class NotNullRule<T>: Rule<T?> {
    override fun validate(primitive: T?): Boolean = primitive != null
    override fun describeFailure(primitive: T?): String = "Value was null"
}

// We'll make a Civilizable that contains a list of error messages
interface ErrorCollectingCivilizable<T>: Civilizable<T> {
    val errors: List<String>
}

// We'll make a Civilizer that collects error messages
class ErrorCollectingCivilizer<T: Any?>: Civilizer<T?, Rule<T?>, ErrorCollectingCivilizable<T?>> {
    override val variations = listOf(
        createVariation(
            { object: ErrorCollectingCivilizable<T?> {
                override val value = it
                override val errors = listOfNotNull(
                    NotNullRule<T>().takeUnless { rule -> rule.validate(it) }?.describeFailure(it)
                )
            }},
            allConditions(),
            NotNullRule<T>()
        )
    )
}

// Now we can use this Civilizer to collect error messages
val errorCollectingCivilizer = ErrorCollectingCivilizer<String?>()

println((errorCollectingCivilizer of null)?.errors)  // ["Value was null"]
println((errorCollectingCivilizer of "Not null")?.errors)  // []
```

## Real-World Tutorial 1: Validating Email Addresses

In this example, we will validate email addresses. Email validation is a common scenario in many applications.

```kotlin
import java.util.regex.Pattern

interface Email : Civilizable<String> {
    class Valid(override val value: String) : Email
}

class EmailRule : Rule<String> {
    private val emailPattern: Pattern = Pattern.compile(
        "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,6}\$"
    )

    override fun validate(primitive: String): Boolean = emailPattern.matcher(primitive).matches()
}

class EmailCivilizer : Civilizer<String, EmailRule, Email> {
    override val variations = listOf(
        createVariation(Email::Valid, allConditions(), EmailRule())
    )
}

val emailCivilizer = EmailCivilizer()
val email: Email = emailCivilizer.of("test@example.com")
println("${email.value} is ${email::class.qualifiedName}")
```

## Real-World Tutorial 2: Password Strength Validation

A very common use case is to check the strength of a password. We can use Civilizable and Rule to implement a password strength checker.

```kotlin
interface Password : Civilizable<String> {
    class Strong(override val value: String) : Password
    class Weak(override val value: String) : Password
}

class PasswordRule : Rule<String> {
    override fun validate(primitive: String): Boolean = primitive.length >= 8
}

class PasswordCivilizer : Civilizer<String, PasswordRule, Password> {
    override val variations = listOf(
        createVariation(Password::Strong, allConditions(), PasswordRule()),
        createVariation(Password::Weak, noConditions())
    )
}

val passwordCivilizer = PasswordCivilizer()
val password: Password = passwordCivilizer.of("weakpass")
println("${password.value} is ${password::class.qualifiedName}")
```

## Real-World Tutorial 3: Validating User Input

A common requirement in application development is to validate user input. In this example, we will check if a user's age input is within a certain range.

```kotlin
interface Age : Civilizable<String> {
    class Adult(override val value: String) : Age
    class Minor(override val value: String) : Age
}

class AgeRule : Rule<String> {
    override fun validate(primitive: String): Boolean = primitive.toIntOrNull() in 18..120
}

class AgeCivilizer : Civilizer<String, AgeRule, Age> {
    override val variations = listOf(
        createVariation(Age::Adult, allConditions(), AgeRule()),
        createVariation(Age::Minor, noConditions())
    )
}

val ageCivilizer = AgeCivilizer()
val age: Age = ageCivilizer.of("17")
println("${age.value} is ${age::class.qualifiedName}")
```

## Real-World Tutorial 4: Validating Credit Card Numbers

Validating a credit card number can be useful in many applications. This example will check if the card number is of a valid length.

```kotlin
interface CreditCard : Civilizable<String> {
    class Valid(override val value: String) : CreditCard
    class Invalid(override val value: String) : CreditCard
}

class CreditCardRule : Rule<String> {
    override fun validate(primitive: String): Boolean = primitive.replace(" ", "").length == 16
}

class CreditCardCivilizer : Civilizer<String, CreditCardRule, CreditCard> {
   

 override val variations = listOf(
        createVariation(CreditCard::Valid, allConditions(), CreditCardRule()),
        createVariation(CreditCard::Invalid, noConditions())
    )
}

val cardCivilizer = CreditCardCivilizer()
val card: CreditCard = cardCivilizer.of("1234 5678 9012 3456")
println("${card.value} is ${card::class.qualifiedName}")
```

## Tutorial 8: Civilizing a PhoneNumber

Let's create a `PhoneNumberCivilizer` that transforms a `String` primitive representing a phone number into a `PhoneNumber` object. We will override the `value` property to be of type `Long` instead of `String`:

```kotlin
data class PhoneNumber(override val value: Long) : Civilizable<Long>

class PhoneNumberCivilizer : Civilizer<String, Rule<String>, PhoneNumber>, Rule<String> {
    override fun validate(primitive: String): Boolean = primitive.matches(Regex("\\d{10}"))
    override val variations = listOf(createVariation(::PhoneNumber, allConditions(), this))
}

val phoneNumberCivilizer = PhoneNumberCivilizer()
val phoneNumberPrimitive = "1234567890" // this is your primitive value
try {
    val phoneNumber: PhoneNumber = phoneNumberCivilizer of phoneNumberPrimitive
    println("${phoneNumber.value} is a valid phone number")
} catch (e: IllegalArgumentException) {
    println("Failed to civilize the value: ${e.message}")
}
```

## Tutorial 9: Civilizing a Coordinate

Let's create a `CoordinateCivilizer` that transforms a pair of latitude and longitude values into a `Coordinate` object. We will override the `value` property to be of type `Pair<Double, Double>`:

```kotlin
data class Coordinate(override val value: Pair<Double, Double>) : Civilizable<Pair<Double, Double>>

class CoordinateCivilizer : Civilizer<Pair<Double, Double>, Rule<Pair<Double, Double>>, Coordinate>,
    Rule<Pair<Double, Double>> {
    override fun validate(primitive: Pair<Double, Double>): Boolean {
        val (latitude, longitude) = primitive
        return latitude in -90.0..90.0 && longitude in -180.0..180.0
    }

    override val variations = listOf(createVariation(::Coordinate, allConditions(), this))
}

val coordinateCivilizer = CoordinateCivilizer()
val coordinatePrimitive = Pair(37.7749, -122.4194) // this is your primitive value
try {
    val coordinate: Coordinate = coordinateCivilizer of coordinatePrimitive
    println("${coordinate.value.first}, ${coordinate.value.second} is a valid coordinate")
} catch (e: IllegalArgumentException) {
    println("Failed to civilize the value: ${e.message}")
}
```

## Tutorial 10: Civilizing a CurrencyAmount

Let's create a `CurrencyAmountCivilizer` that transforms a decimal value representing a currency amount into a `CurrencyAmount` object. We will override the `value` property to be of type `BigDecimal`:

```kotlin
import java.math.BigDecimal
import java.util.Currency

data class CurrencyAmount(override val value: BigDecimal) : Civilizable<BigDecimal>

class CurrencyAmountCivilizer : Civilizer<String, Rule<String>, CurrencyAmount>, Rule<String> {
    override fun validate(primitive: String): Boolean {
        return try {
            BigDecimal(primitive)
            true
        } catch (e: NumberFormatException) {
            false
        }
    }

    override val variations = listOf(createVariation(::CurrencyAmount, allConditions(), this))
}

val currencyAmountCivilizer = CurrencyAmountCivilizer()
val currencyAmountPrimitive = "99.99" // this is your primitive value
try {
    val currencyAmount: CurrencyAmount = currencyAmountCivilizer of currencyAmountPrimitive
    println("${currencyAmount.value} is a valid currency amount")
} catch (e: IllegalArgumentException) {
    println("Failed to civilize the value: ${e.message}")
}
```

## Tutorial 11: Civilizing a BooleanFlag

Let's create a `BooleanFlagCivilizer` that transforms a boolean value represented as a `String` into a `BooleanFlag` object. We will override the `value` property to be of type `Boolean`:

```kotlin
data class BooleanFlag(override val value: Boolean) : Civilizable<Boolean>

class BooleanFlagCivilizer : Civilizer<String, Rule<String>, BooleanFlag>, Rule<String> {
    override fun validate(primitive: String): Boolean {
        return primitive.equals("true", ignoreCase = true) || primitive.equals("false", ignoreCase = true)
    }

    override val variations = listOf(createVariation(::BooleanFlag, allConditions(), this))
}

val booleanFlagCivilizer = BooleanFlagCivilizer()
val booleanFlagPrimitive = "true" // this is your primitive value
try {
    val booleanFlag: BooleanFlag = booleanFlagCivilizer of booleanFlagPrimitive
    println("${booleanFlag.value} is a valid boolean flag")
} catch (e: IllegalArgumentException) {
    println("Failed to civilize the value: ${e.message}")
}
```

Each of these tutorials showcases the power and flexibility of the Civilizer library. You can define your own rules and conditions to civilize a wide variety of primitive types. The library provides a structured and elegant way to handle and validate primitive data in your Kotlin applications.

Remember to explore the [API Reference](wiki/API-Reference) for a comprehensive view of the library's interfaces and methods. If you encounter any challenges, check out the [FAQ](wiki/FAQ) page for assistance.
