# UIKit extensions

### UIColor

| Method / Variable | Input list | Type / Return type | Description |
|:------------------------------:|:----------------------------------------------------------------------------:|:------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------:|
|  `init(_:)` | `hexString: String` | `UIColor` | Initialize `UIColor` with a String representing color in hex format |
| `toHexString()` | - | `String` | Returns a string containing the hex format of current UIColor |

<div id='id-uicolor-example'/>

#### Examples

```swift
//init(hexString: String)
let customColor = UIColor(hexString: "#123456")

//toHexString
print(UIColor.red.toHexString())
```

***

### UIImage

| Method / Variable | Input list | Type / Return type | Description |
|:------------------------------:|:----------------------------------------------------------------------------:|:------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------:|
|  `init(_:)` | `base64String: String` | `UIImage?` | Initialize an UIImage with given Base64 string `b64Text` |
| `toBase64String(_:)` | `maxSize: Int64` | `String?` | Converts current UIImage to Base64 string |

<div id='id-uiimage-example'/>

#### Examples

```swift
//init(base64String: String)
let myImage = UIImage(base64String: self.base64String)

//toBase64String
print(myImage?.toBase64String(maxSize: Int64.max)) //keep original size
```

***

### UILabel and UITextField

| Method / Variable | Input list | Type / Return type | Description |
|:------------------------------:|:----------------------------------------------------------------------------:|:------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------:|
| `notNilText` | - | `String` | Returns current text or an empty `String` if it was `nil` |

<div id='id-uiimage-example'/>

#### Examples

```swift
//notNilText
print(self.myLabel.notNilText)
print(self.myTextField.notNilText)
```

***

### UIView

| Method / Variable | Input list | Type / Return type | Description |
|:------------------------------:|:----------------------------------------------------------------------------:|:------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------:|
| `nibName` | - | `String` | Returns current `View`s class name |
| `nib` | - | `UINib` | Returns current `View`s nib with `nil` bundle |
| `dropShadow(_:, _:)` | `withRadius: CGFloat, offset: CGSize` | - | Adds a black shadow to the current `layer` with given shadow radius `withRadius` and specified shadow offset `offset` |
| `radius` | - | `CGFloat` | Use to access the current layers `cornerRadius` |
| `borderWidth` | - | `CGFloat` | Use to access the current layers `borderWidth` |
| `borderColor` | - | `UIColor` | Use to access the current layers `borderColor` |
| `transform(_:)` | `scale: CGFloat` | - | Sets the current `transform` to a `CGAffineTransform` with given `scale` |
| `shake()` | - | - | Shake current view by adding the `CGAffineTransform` with animation |

<div id='id-uiimage-example'/>

#### Examples

```swift
//nibName
self.tableView.register(MyCustomCell.nib, forCellReuseIdentifier: MyCustomCell.nibName)

//nib
let myView = MyCustomView.nib.instantiate(withOwner: nil, options: nil)

//dropShadow
self.shadowView.dropShadow()

//radius
self.container.radius = 10.0

//borderWidth
self.errorView.borderWidth = onePx

//borderColor
self.errorView.borderColor = UIColor(hexString: "#00FF00")

//transform()
self.squareView.transform(2) //make view 2x larger

//shake()
self.errorBadgeView.shake()
```

***

### UIViewController

| Method / Variable | Input list | Type / Return type | Description |
|:------------------------------:|:----------------------------------------------------------------------------:|:------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------:|
| `identifier` | - | `String` | Returns current `ViewController`s class name |
| `navigationIdentifier` | - | `String` | Returns current `ViewController`s class name with the String `NC` in the end of it |

<div id='id-uiviewcontroller-example'/>

#### Examples

```swift
//You just have to set the same class name as the storyboard identifier
//and you can get rid of hard-coding ViewControllers identifier

//identifier
let vc = UIStoryboard(name: "Main", bundle: nil).instantiateViewController(withIdentifier: MyCustomViewController.identifier)

let nc = UIStoryboard(name: "Main", bundle: nil).instantiateViewController(withIdentifier: MyCustomViewController.navigationIdentifier)
```

***

### UITableView

| Method / Variable | Input list | Type / Return type | Description |
|:------------------------------:|:----------------------------------------------------------------------------:|:------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------:|
| `register(_:)` | `nibsAndIdentifiers: (UINib, String)...` | - | Registers all nib objects containing a cell with the tableView under a specified identifiers |

<div id='id-uitableview-example'/>

#### Examples

```swift
self.tableView.register(
    (HeaderCell.nib, HeaderCell.nibName),
    (BodyCell.nib, BodyCell.nibName),
    (FooterCell.nib, FooterCell.nibName)
)
```
