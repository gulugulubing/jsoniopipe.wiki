### Goals of the Project

While the original library provided customization through UDAs and `fromJSON`/`toJSON` methods, we expected to architect a fundamentally more flexible and robust system that would gives users complete freedom to customize every aspect of serialization and deserialization according to their specific needs — without requiring modifications to the core implementation.

### What We Did

We designed and implemented a comprehensive policy-based architecture for the deserialization core, transforming it from a monolithic procedure into a highly configurable system:

1.  **Designed and Implemented a Policy System:** We created the `DefaultDeserializationPolicy` template as the cornerstone of the new architecture. This policy provides configurable rules for:
    *   **Case Sensitivity:** Introducing case-insensitive matching of JSON keys to struct member names.
    *   **Security:** Implementing a mandatory **maximum parsing depth limit** (`maxDepthAvailable`) to prevent Stack Overflow exceptions and Denial-of-Service attacks from maliciously deep JSON structures.

2.  **Refactored the Core Deserialization Engine:** We decomposed the large, monolithic `deserializeImpl` functions into a structured sequence of finer-grained, overridable hooks (`onObjectBegin`, `onField`, `onObjectEnd`, `onArrayElement`, etc.). This modular design separates concerns, eliminates code duplication, and creates a clear framework for extensibility. For instance:
```mermaid
graph TD
    A[deserialize] --> B[Policy.deserializeImpl]
    B --> C{Type Dispatch}
    
    C -->|Struct/Class| D[call onObjectBegin]
    C -->|Associative Array| D
    C -->|Static/Dynamic Array| E[call onArrayBegin]
    C -->|Value Type| F[Parse Value Type]
    
    subgraph ObjectFlow[Object Processing]
        D --> G[Loop through fields]
        G --> H[call onField]
        H --> I[Recursive call<br>Policy.deserializeImpl]
        I --> G
        G --> J[call onObjectEnd]
    end
    
    subgraph ArrayFlow[Array Processing]
        E --> K[Loop through elements]
        K --> L[call onArrayElement]
        L --> M[Recursive call<br>Policy.deserializeImpl]
        M --> K
        K --> N[call onArrayEnd]
    end

    J --> O[Return Result]
    N --> O
    F --> O
```

3.  **Enhanced Safety and Robustness:** We fortified the library against common errors and malicious input by integrating the new policy system.
    *   Added explicit bounds checking for static arrays, throwing descriptive errors on overflow.
    *   The depth-limit counter actively prevents stack exhaustion from nested structures.
    *   Improved error messages for missing required fields.

4.  **Authored a Comprehensive Test Suite:** We developed an extensive suite of unit tests validating all new features (case insensitivity, depth limits, policy usage) and bug fixes, ensuring reliability and providing clear examples of the new capabilities.

### The Current State

The deserialization processs now offers a superior, enterprise-grade level of customization.

*   **The deserializer is now secure and robust,** actively protected against deep recursion and malformed data attacks through the policy system.
*   **The new API is vastly more flexible and powerful while maintaining full backward compatibility.** Users can now effortlessly tailor the deserialization process to their specific needs by implementing custom policies, moving far beyond the limitations of simple UDAs.
*   **The codebase is future-proof and maintainable.** The new hook-based architecture provides clear integration points for any future enhancements, making the system easy to extend and debug.
*   **It is thoroughly tested,** with a high degree of confidence in its correctness for both existing functionality and the new advanced features.

### How to use
1. Custom policy:
```d
unittest
{
    import std.datetime.date;
    static struct DTStringPolicy {
        void deserializeImpl(JT, T)(ref JT tokenizer, ref T item) {
            static if (is(T == DateTime))
            {
                // customized deserialization
                auto jsonItem = tokenizer.nextSignificant
                    .jsonExpect(JSONToken.String, "Parsing DateTime");
                item = DateTime.fromSimpleString(extractString!string(jsonItem, tokenizer.chain));
            }
            else {
                // default to module behavior
                .deserializeImpl(this, tokenizer, item);
            };
        }
    }

    auto pol = DTStringPolicy();
    auto dt = deserialize!DateTime(`"2001-Jan-01 12:00:00"`, pol);
    assert(dt == DateTime(2001, 1, 1, 12, 0, 0));

    static struct Person {
        string name;
        int age;
        DateTime dob;
    }

    auto jsonStr = `{
        "name": "John Doe",
        "age": 30,
        "dob" : "2001-Jan-01 12:00:00"
    }`;
    auto p = deserialize!Person(jsonStr, pol);
    assert(p.name == "John Doe");
    assert(p.age == 30);
    assert(p.dob == DateTime(2001, 1, 1, 12, 0, 0));
}
```


2. Case insensitivity:
```d
unittest
{
    static struct S {
        string userName;
        @alternateName("pet") string dogName;
        int age;
    }
    auto jsonStr = `{"username": "Alice", "PET": "Buddy", "AGE": 30}`;
    auto policy = DefaultDeserializationPolicy!true();
    auto s = deserialize!S(jsonStr, policy);
    assert(s.userName == "Alice");
    assert(s.dogName == "Buddy");
    assert(s.age == 30);
}
```

3. Maximum nested depth check:
```d
unittest
{
    static struct T {
        string name;
	      @extras JSONValue!string stuff;
    }

    auto jsonStr = `{
        "name": "valid", 
        "a": "another string", 
        "b": 2, 
        "c": 8.5,
        "pet1": {
            "name": "Fido", 
            "age": 5
        },
        "pet2": {
            "name": "Rex", 
            "age": 3
        }
      }`;

    auto policy1 = DefaultDeserializationPolicy!false(1); // Set max depth to 1
    import std.exception;
    // This should throw an exception because the depth exceeds 1
    assertThrown!JSONIopipeException(
        deserialize!T(jsonStr, policy1)
    );

    // Now deserialize with a higher max depth
    auto policy2 = DefaultDeserializationPolicy!false(2); // Set max depth to 2
    auto t = deserialize!T(jsonStr, policy2);
    assert(t.name == "valid");
    assert(t.stuff.object["a"].type == JSONType.String);
    assert(t.stuff.object["a"].str == "another string");
    assert(t.stuff.object["b"].type == JSONType.Integer);
    assert(t.stuff.object["b"].integer == 2);
    assert(t.stuff.object["c"].type == JSONType.Floating);
    assert(t.stuff.object["c"].floating == 8.5);
    assert(t.stuff.object["pet1"].type == JSONType.Obj);
    assert(t.stuff.object["pet1"].object["name"].type == JSONType.String);
    assert(t.stuff.object["pet1"].object["name"].str == "Fido");
    assert(t.stuff.object["pet1"].object["age"].type == JSONType.Integer);
    assert(t.stuff.object["pet1"].object["age"].integer == 5);
    assert(t.stuff.object["pet2"].type == JSONType.Obj);
    assert(t.stuff.object["pet2"].object["name"].type == JSONType.String);
    assert(t.stuff.object["pet2"].object["name"].str == "Rex");
    assert(t.stuff.object["pet2"].object["age"].type == JSONType.Integer);
    assert(t.stuff.object["pet2"].object["age"].integer == 3);
}
```

### What's left to do

The most significant area for future development is **Serialization Policy Integration**. The current implementation successfully introduced a powerful policy-based architecture for deserialization, but this framework remains incomplete on the serialization side.

The next step is to design and implement a symmetrical `SerializationPolicy` API that would provide the same level of customization for the serialization process that the `DeserializationPolicy` provides for parsing. This would allow users to control aspects such as:

*   Field ordering and whitespace formatting in the output JSON
*   Custom value formatting for specific types
*   Conditional omission of fields based on runtime values
*   Alternative strategies for handling circular references

This integration is the natural evolution of the policy system, aiming to create a fully bidirectional and customizable serialization framework.

### Acknowledgements
I would like to extend my sincere gratitude to the [D Language Foundation](https://github.com/dlang) for providing this incredible opportunity through the Google Summer of Code program. This project has been an invaluable learning experience that allowed me to deepen my understanding of the D language, compile-time metaprogramming, and API design principles.

Special thanks to my mentors [@Adam Wilson](https://github.com/LightBender), [@Steven Schveighoffer](https://github.com/schveiguy) and [@Ben Jones](https://github.com/benjones) for their guidance, code reviews, and patience throughout the development process.
