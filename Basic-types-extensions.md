- [Collection](#id-collection)
  - [Example](#id-collection-example)
- [Bool](#id-bool)
  - [Example](#id-bool-example)
- [Double](#id-double)
  - [Example](#id-double-example)
- [Int](#id-int)
  - [Example](#id-int-example)
- [String](#id-string)
  - [Example](#id-string-example)


<div id='id-collection'/>

### Collection

| Method / Variable | Input list | Type / Return type | Description |
|:------------------------------:|:----------------------------------------------------------------------------:|:------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------:|
|  `isNotEmpty` | - | `Bool` |  Indicates whether this collection has at least 1 item |
| `mapIndexed( _: )` | `transform: (Element, Int) -> T` |  `[T]` | Same as `map( _: )` with `index` parameter |
| `forEachIndexed( _: )` | `body: (Element, Int) -> Void` | - | Same as `forEach( _: )` with `index` parameter |
| `reduceIndexed( _:, _: )` | `initialResult: Result, nextPartialResult: (Result, Element, Int) -> Result` | `T` | Same as `reduce` with `index` parameter |
| `reduceRight( _:, _: )` | `initialResult: Result, nextPartialResult: (Result, Element) -> Result` | `T` | Same as `reduce` but in reverse order |
| `reduceRightIndexed( _:, _: )` | `initialResult: Result, nextPartialResult: (Result, Element, Int) -> Result` | `T` | Same as `reduceRight` with index parameter |
|  `getOrNull( _: )` | `index: Index` | `Element?` | Returns an element at the given `index` or `nil` if the `index` is out of bounds of this array. |
| `getOrElse( _:, _: )` | `index: Index, defaultValue: (Index) -> Element` |  `Element` | Returns an element at the given `index` or the result of calling the `defaultValue` function if the `index` is out of bounds of this array. |
| `filterNot( _: )` | `predicate: (Element) -> Bool` | `[Element]` | Returns a list containing all elements NOT matching the given `predicate` |

<div id='id-collection-example'/>

#### Examples

```swift
//isNotEmpty
if myArray.isNotEmpty {
    print("Not empty!")
}

//mapIndexed
let intArray: [Int?] = myArray.mapIndexed { item, index in
    print(index)
    return Int(item)
}

//forEachIndexed
myArray.forEachIndexed { (item, index) in
    print("index of \(item) is: \(index)")
}

//reduceIndexed
let cat = myArray.reduceIndexed("") { prev, item, index in
    print(index)
    return "\(prev)-\(item)"
}

//reduceRight
let reversedCat = myArray.reduceRight("") { prev, item in
    return "\(prev) - \(item)"
}

//reduceRightIndexed
let reversedCat = myArray.reduceRight("") { prev, item, index in
    print(index)
    return "\(prev) - \(item)"
}

//getOrNull
let item = myArray.getOrNull(12)

//getOrElse
let item = myArray.getOrElse(10) { _ in return "defaultValue" }

//filterNot
let notNullArray = intArray.filterNot { $0 == nil }
```

<div id='id-bool'/>

### Bool

| Method / Variable | Input list | Type / Return type | Description |
|:-----------------:|:----------:|:------------------:|:------------------------------------:|
| `not` | - | `Bool` | Returns the inverse of this boolean. |

<div id='id-bool-example'/>

#### Examples

```swift
//not
if self.successful.not {
   self.showError()
}

```

<div id='id-double'/>

### Double

| Method / Variable | Input list | Type / Return type | Description |
|:-----------------:|:----------:|:------------------:|:--------------------------------------------:|
| toString() | - | `String` | Returns a `String` representing this value |
| toInt() | - | `Int` | Returns the `Int` representing this `Double` |

<div id='id-double-example'/>

#### Examples

```swift
//toString
print(myDouble.toString())

//toInt
let myInt = myDouble.toInt()
```

<div id='id-int'/>

### Int

| Method / Variable | Input list | Type / Return type | Description |
|:---------------------------:|:------------:|:------------------:|:----------------------------------------------------------------------:|
| `toString()` | - | `String` | Returns a `String` representing this value |
| `toInt64()` | - | `Int64` | Returns the `Int64` representing this `Int` |
| `toDouble()` | - | `Double` | Returns the `Double` representing this `Int` |
| `separateByCharacter( _: )` | `ch: String` | `String` | Returns a `String` representing this value separated by `ch` character |

<div id='id-int-example'/>

#### Examples

```swift
//myInt = 10000000

//toString
print(myInt.toString())

//toInt64
let myLong = myInt.toInt64()

//toDouble
let myDouble = myInt.toDouble()

//separateByCharacter
print(myInt.separateByCharacter(ch: ",")) //10,000,000
```

<div id='id-string'/>

### String

| Method / Variable | Input list | Type / Return type | Description |
|:---------------------------:|:------------:|:------------------:|:----------------------------------------------------------------------:|
| `isNotEmpty` | - | `Bool` | A Boolean value indicating whether a string has at least one characters |
| `isBlank` | - | `Bool` | Returns `true` if this string is empty or consists solely of whitespace characters |
| `isNotBlank` | - | `Bool` | Returns `true` if this char sequence is not empty and contains some characters except of whitespace characters |
| `toInt()` | - | `Int?` | Parses the string as an `Int` number and returns the result, or nil if the string could not be parsed as `Int` |
| `toDouble()` | - | `Double?` | Parses the string as an `Double` number and returns the result, or nil if the string could not be parsed as `Double` |
| `toBool()` | - | `Bool?` | Parses the string as an `Bool` value and returns the result, or nil if the string was neither true nor false |
| `toJsonObject()` | - | `JSONObject?` | Tries to make a `JSONObject` (aka `String: Any`) from this string and returns the value |
| `toJsonArray()` | - | `JSONArray?` | Tries to make a `JSONArray` (aka `Array<JSONObject>`) from this string and returns the value |

<div id='id-string-example'/>

#### Examples

```swift
let str1 = ""
let str2 = "FALse"
let str3 = "34"
let str4 = "{\"Key1\":\"Value1\"}"
let str5 = "[1,2,3,4]"

if str1.isNotEmpty {
    print("Not empty!")
}

if str2.isBlank {
    print("Blank!")
}

if str2.isNotBlank {
    print("Not blank!")
}

//toInt
let myInt = str3.toInt()

//toDouble
let myDouble = str3.toDouble()

//toBool
let myBool = str2.toBool()

//toJsonObject
let object = str4.toJsonObject()

//toJsonArray
let array = str5.toJsonArray()
```