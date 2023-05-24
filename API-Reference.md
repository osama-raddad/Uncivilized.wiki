## API Reference

Welcome to the API Reference page. Here you'll find detailed descriptions of the key interfaces and classes of the Civilizer library. Each interface or class is accompanied by its brief explanation, properties, and methods, along with usage examples when applicable.

### 1. Civilizable<PRIMITIVE>

An interface that denotes that a type is capable of being civilized from a primitive type.

**Properties:**
- `val value: PRIMITIVE`: The value of the primitive type that can be civilized.

### 2. Rule<PRIMITIVE>

A functional interface that validates whether a given primitive can be civilized.

**Methods:**
- `fun validate(primitive: PRIMITIVE): Boolean`: Validates the given primitive.

### 3. Condition<PRIMITIVE, RULE : Rule<PRIMITIVE>>

An interface that checks whether the provided rule holds for the given primitive.

**Methods:**
- `fun run(primitive: PRIMITIVE, rule: Array<out RULE>): Boolean`: Runs the condition on the given primitive using the provided rules.

### 4. Variation<PRIMITIVE, RULE : Rule<PRIMITIVE>, OBJECT : Civilizable<PRIMITIVE>>

An interface that applies a rule and a condition to a primitive, providing a civilized object as a result.

**Properties:**
- `val rule: Array<out RULE>`
- `val condition: Condition<PRIMITIVE, RULE>`
- `val declaration: Declaration<PRIMITIVE, OBJECT>`

### 5. Civilizer<PRIMITIVE, RULE : Rule<PRIMITIVE>, OBJECT : Civilizable<PRIMITIVE>>

A main interface for a tool that can civilize a given primitive using a set of variations.

**Properties:**
- `val variations: Collection<Variation<PRIMITIVE, RULE, OBJECT>>`

**Methods:**
- `infix fun of(value: PRIMITIVE): OBJECT`: Civilizes the given primitive into an OBJECT.
- `fun allConditions(): Condition<PRIMITIVE, RULE>`: Returns a condition that checks if all rules are valid for a given primitive.
- `fun anyConditions(): Condition<PRIMITIVE, RULE>`: Returns a condition that checks if any rule is valid for a given primitive.
- `fun createVariation(declaration: Declaration<PRIMITIVE, OBJECT>, condition: Condition<PRIMITIVE, RULE>, vararg rule: RULE): Variation<PRIMITIVE, RULE, OBJECT>`: Creates a variation using the provided declaration, condition, and rules.

Please visit the [Tutorials](wiki/Tutorials) page to see these interfaces in action, or the [Contributing](wiki/Contributing) page to see how you can extend the functionality of the Civilizer library.