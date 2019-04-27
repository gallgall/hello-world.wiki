* # Optional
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
* Property observers (`willSet`, `didSet`, ...)
   1. NOT be called at init (work-around by using defer but NOT encourage).
   2. `didSet` NOT use with `get`
* 