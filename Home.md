## Home

Welcome to the Civilizer library - a robust toolkit designed to combat Primitive Obsession in software development. Our library provides a standard and effective approach to onboarding and validating primitive data types at the edge of your system, transforming them into more complex, useful objects. This enhancement in data handling can help eliminate ambiguity, reduce potential bugs, and improve the overall clarity of your code.

### Overview

At its core, the Civilizer library operates on a set of intuitive, well-defined interfaces that encapsulate the process of data validation and transformation:

1. **Civilizable:** An interface that marks a type as capable of being civilized from a primitive type.

2. **Rule:** A functional interface that validates whether a given primitive can be civilized.

3. **Condition:** An interface that checks whether the provided rule holds for the given primitive.

4. **Variation:** An interface that applies a rule and a condition to a primitive, providing a civilized object as a result.

5. **Civilizer:** A main interface for a tool that can civilize a given primitive using a set of variations - each containing rules and conditions.

To illustrate these concepts, the library includes a practical example, `RealNumberCivilizer`, which transforms a `String` into a `RealNumber` if it can be parsed as a `Double`.

### Navigating this Wiki

This Wiki serves as a comprehensive resource to help you explore and understand the Civilizer library. Here's what you can expect from each section:

- [Getting Started](wiki/Getting-Started): Quickstart guide to install and use the library.

- [API Reference](wiki/API-Reference): Detailed information about each interface and function of the library.

- [Tutorials](wiki/Tutorials): In-depth examples and use-cases for the library's features.

- [Contributing](wiki/Contributing): Guidelines to help you contribute to the improvement and growth of the library.

- [FAQ](wiki/FAQ): Solutions and answers to common queries and issues.

- [Glossary](wiki/Glossary): Definitions of key terms and concepts used in the library.

### Community and Support

We believe in growing together as a community. Feel free to raise an issue, suggest a feature, or simply discuss concepts related to the library on our [GitHub Issues](https://github.com/osama-raddad/Uncivilized/issues) page. We're eager to hear your feedback!

We hope you find the Civilizer library valuable and look forward to seeing the amazing things you'll build with it.

Happy coding!
