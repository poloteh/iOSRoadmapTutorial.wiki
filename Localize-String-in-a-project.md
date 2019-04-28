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

3. Create Localizable.plist File


### Usage

` label.text = localize.Accept // Accept`
   