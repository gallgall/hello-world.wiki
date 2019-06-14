# Encapsulation
* Obj-C: only for Class.
* Swift: for Class, Struct, Enum.

# Optional
```swift
var name1: String
var name2: String?
var name3: String!
```
* name1: does NOT have any change to be `nil`.
* name2: marks as optional, need unwrap before use => SAFE.
* name3: marks as optional, NO need unwrap before use because it's be implicit forced unwrap alltimes => NOT SAFE.

# Property
* Store property => in Class, Struct.
* Computed property => in Class, Struct, Enum. 
* Property observers (`willSet`, `didSet`)
  1. NOT be called at init (work-around by using defer but NOT encourage).
  2. `didSet`, `willSet` CANNOT use with `get`.
* Type properties: properties belong to the type itself
  1. for defining values that universal to all instances of particular type.
  2. stored properties must have default value (because type itself doesn't have initializer).
  3. `static` vs `class`: `static` properties cannot be overrided. So with stored type properties => use `class`.

# Enum
* Any enum with string, integer or floating-point raw type => auto conforms RawRepresentable.
  1. Integer enum: start from `0`.
* Associated values:
```swift
case iphone(os: String)
```

# @dynamicMemberLookup
* Implement subscript(dynamicMember member: String) -> String.

# Value types
> is type whose value is copied when it's assigned to a variable or constant, or when it's passed to a function

contains: all of basic types in Swift (integers, floating-point numbers, booleans, strings, arrays and dictionaries) **are implemented as structure**.

# Function vs Method
> methods are just functions that are associated with a type

# Designated vs Convenience initializers
* Designated: primary (few, common is 1)
  1. init all properties introduced by that class.
  2. all superclass's initializer (if need).
* Convenience: secondary (much as you need)
* 3 rules:
> 1. A designated initializer must call a designated initializer from its immediate superclass.
> 2. A convenience initializer must call another initializer from the same class.
> 3. A convenience initializer must ultimately call a designated initializer.
* Swift initilalizer has 2 phases.

# Automatic initializer inheritance
Automatically inherited if:
> Rule 1: Your subclass doesn't define any designated initializers.
> Rule 2: Your subclass provides an implementation of all its superclass designated initializers.

# Failable initializer
```swift
init?()
```
