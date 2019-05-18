<div id='id-general'/>

### General helper variable/method

| Method / Variable | Input list | Type / Return type | Description |
|:---------------------------:|:------------:|:------------------:|:----------------------------------------------------------------------:|
| `onePx` | - | `CGFloat` | Returns a `CGFloat` value representing one pixel of the main screen |
| `doRepeat(_:, _:)` | `times: Int, action: (Int) -> Void` | - | Executes the given function `action` specified number of `times`. A zero-based index of current iteration is passed as a parameter to `action` |
| `randomNumber(_:)` | `range: ClosedRange` | `T : SignedInteger` | Random number in range [start, end) |
| `with<T, R>(_:, _:)` | `receiver: T, block: (T) -> R` | `R` | Calls the specified function `block` with the given `receiver` as its receiver and returns its result |
| `runOnMainThread(_:)` | `block: () -> Void` | - | Run the sepicified function `block` in main queue |
| `doAfter(_:, _:, _:)` | delaySeconds: Double, queue: DispatchQueue, block: () -> Void | - | Run the sepicified function `block` in the given queue `queue` with specified delay `delaySeconds`. Default queue in `main` |

#### Examples
```swift
//onePx
self.separatorViewHeightConstraint.constant = onePx

//doRepeat
doRepeat(times: 10) { (index) in
    print("printing for \(index) times")
}

//randomNumber
let rndNumber: Int = randomNumber(inRange: 0...10)

//with
with(self.headerView.tableView) {
    $0.frame = CGRect(origin: .zero, size: self.view.frame.size)
    $0.translatesAutoresizingMaskIntoConstraints = false
    $0.separatorStyle = .none
    $0.backgroundColor = .white
} //instead of writing self.headerView.tableView in each line

//runOnMainThread
runOnMainThread {
    self.loadingIndicator.stopAnimating()
}

//doAfter
doAfter(2.5) {
    self.beginViewAnimation()
}

doAfter(1.0, on: .global(qos: .default)) {
    self.fetchDataFromDB()
}
```

***

### JSON helper methods
| Method / Variable | Input list | Type / Return type | Description |
|:---------------------------:|:------------:|:------------------:|:----------------------------------------------------------------------:|
| `getValue<T>(_:, _:)` | `input: Any?, subscripts: Any...` | `T?` | Extract and return value assigned by the given key sequence in `JSONObject` or `JSONArray` |

#### Examples

```swift
/*
 myObject ->
 
 {
    "Key1": "Value1",
    "Key2": "Value2",
    "Key3": {
        "Key3-1": false,
        "Key3-2": 12,
        "Key3-3": [
            "ArrayItem1",
            {
                "Arr-Key-1": 12.3
            }
        ],
    },
 }
*/
let v1: String? = getValue(input: myObject, subscripts: "Key1")
let v2: Bool? = getValue(input: myObject, subscripts: "Key3", "Key3-1")
let v3: Int? = getValue(input: myObject, subscripts: "Key3", "Key3-2")
let v4: Double? = getValue(input: myObject, subscripts: "Key3", "Key3-3", 1, "Arr-Key-1")
```
