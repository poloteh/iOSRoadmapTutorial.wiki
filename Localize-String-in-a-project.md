# A few ways to localize the string. 

1. Normal using NSLocalizedString(key: String, comment: String) and create Strings File
2. Using Property List File(plist) and few extension.

### Recommend using Property List file.
Easy to maintain, And can avoid build error in Strings File (missing a colon, etc..)


***
### Easy way to maintain string to localized
1. Create a class call Localizator 

```
import Foundation
import UIKit
class Localizator {
    
    static let sharedInstance = Localizator()
    
    lazy var localizableDictionary: NSDictionary! = {
        if let path = Bundle.main.path(forResource: "Localizable", ofType: "plist") {
            return NSDictionary(contentsOfFile: path)
        }
        fatalError("Localizable file NOT found")
    }()
    
    func localize(string: String) -> String {
        guard let localizedString = (localizableDictionary.value(forKey: string) as AnyObject).value(forKey:"value") as? String else {
            
            assertionFailure("Missing translation for: \(string)") // App will crash when string value is not added in Property List(plist)
            return "**Missing \(string)"
        }
        return localizedString
       
    }
}

extension String {
    var localized: String {
        return Localizator.sharedInstance.localize(string: self)
    }
}

```
2. Use enum in for your string to avoid any insertion mistake
```
enum localize{
    static let Accept  = "Accept".localized
    static let Please_Use_This_Message = "Please use this message".localized
   }
```

3. Create Localizable.plist File  and click the localize button in the File Inspector Tab
<img width="728" alt="Screenshot 2019-04-29 at 1 08 28 AM" src="https://user-images.githubusercontent.com/12995269/56867749-a667ea00-6a1b-11e9-8ed2-417d08d70e35.png">
<img width="1129" alt="Screenshot 2019-04-29 at 1 13 02 AM" src="https://user-images.githubusercontent.com/12995269/56867838-fabf9980-6a1c-11e9-8d88-e95a3e1c043f.png">

4. Add your string value in the plist file in the Base, you can view the plist as source code and copy it to another language instead of retyping all the string.
<img width="862" alt="Screenshot 2019-04-29 at 1 14 35 AM" src="https://user-images.githubusercontent.com/12995269/56867840-00b57a80-6a1d-11e9-9644-9fc0504344a5.png">
<img width="1096" alt="Screenshot 2019-04-29 at 1 19 53 AM" src="https://user-images.githubusercontent.com/12995269/56867841-027f3e00-6a1d-11e9-8082-67acbc359b61.png">


### Storyboard
For Storyboard, drag an outlet to code for easy assign the text and maintain.
Additional code to subclass UILabel, create a class UILocalizedLabel. In storyboard change the custom class to
UILocalizedLabel.
```
import Foundation
import UIKit

final class UILocalizedLabel: UILabel {
    override func awakeFromNib() {
        super.awakeFromNib()
        text = text?.localized
    }
}
```
<img width="254" alt="Screenshot 2019-04-29 at 11 15 02 AM" src="https://user-images.githubusercontent.com/12995269/56874946-13a56a80-6a70-11e9-8b44-1a8c6bb6c202.png">

### Usage

` label.text = localize.Accept // Accept接受　 `

### Example
[Example Project](https://github.com/poloteh/TestNSLocalizeString)
# Reference
[Property List](https://www.dcordero.me/posts/a_different_way_to_deal_with_localized_strings_in_swift.html) 

[String Extension ](https://medium.com/@marcosantadev/app-localization-tips-with-swift-4e9b2d9672c9)
   