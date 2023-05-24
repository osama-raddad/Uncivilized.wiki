## Getting Started

Welcome to the Getting Started guide of the Civilizer library! If you're new to Civilizer, this page will provide you with the essentials to hit the ground running. Let's get started.

### Installation

You can add the Civilizer library to your project using Gradle or Maven.

**Gradle:**
```gradle
dependencies {
    implementation 'com.github.user:civilizer:1.0.0'
}
```
**Maven:**
```xml
<dependency>
    <groupId>com.github.user</groupId>
    <artifactId>civilizer</artifactId>
    <version>1.0.0</version>
</dependency>
```
### Basic Usage

Here is a basic example of how you can use the Civilizer library to transform a primitive String into a RealNumber object:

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

In this example, the RealNumberCivilizer validates if the primitive string can be parsed to a double value. If the string passes the validation, it is then transformed into a RealNumber object. If it fails, an IllegalArgumentException is thrown.

### Next Steps

Now that you have successfully onboarded your first primitive, explore more complex use cases in our [Tutorials](wiki/Tutorials) section, or dive deep into the API in the [API Reference](wiki/API-Reference) section. If you encounter any issues or have questions, refer to our [FAQ](wiki/FAQ) section.

Remember, the Civilizer library is about enhancing clarity and reducing ambiguity in your code. Happy civilizing!