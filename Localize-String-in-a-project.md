# A few ways to localize the string. 

1. Normal using NSLocalizedString(key: String, comment: String) and create Strings File
2. Using Property List File(plist) and few extension.

### Recommend using Property List file.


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
2. Use enum in **Extension** File for your string to avoid any mistake of insertion 
```
enum localize{
    static let Accept  = "Accept".localized
    static let Please_Use_This_Message = "Please use this message".localized
   }
```

3. Create Localizable.plist File  and click the localize button in the File Inspector Tab
<img width="728" alt="Screenshot 2019-04-29 at 1 08 28 AM" src="https://user-images.githubusercontent.com/12995269/56867749-a667ea00-6a1b-11e9-8ed2-417d08d70e35.png">

4. Add your string value in the plist file in the Base, you can view the plist as source code and copy it to another language instead of retyping all the string.



### Usage

` label.text = localize.Accept // Accept`
   