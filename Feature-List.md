# Supported Features
- Define an interface (a function with prototype, used as a class)
  - Define property (IDL term: attribute)
    - Readonly property on object (prototype)
    - Read/write property on object (prototype)
    - Static property (class property)
  - Define method (IDL term: operation)
    - Method on object (prototype)
    - Static method
    - Method overload
    - Optional parameter in a method
  - Constructors
- IDL Callback
  - Declare a callback
  - Use callback inside a method of an interface
- Reference an interface in other interface
  - Reference in same IDL file
  - Reference in another IDL file
  - Order of absence doesn't matter
- ArrayBuffer for big binary data
- Const/C++ enum
  - Declare const in an interface
  - Extract enum values from a C++ header file, and then expose them in JavaScript automatically
- Dictionary
- JavaScript Array
- Enum (IDL enum)
  - Enum type converted to std::string in C++
  - Validation of string values in C++
    - Throw TypeError when illegal enum values found as a method argument.
    - No effect on property when assigning to an illegal enum value
- Promise as method return value
- Worker Thread + EventEmitter (+ Promise) model
- All IDL primitive types (incl. DOMString)

# Features Already in Our Radar
- Views of ArrayBuffer, used as 1st-class citizen type
- `stringifier` keyword
- JavaScript exception handling inside C++

# Features We Won't Do
- Partial interface/dictionary/etc.