### Font
Please refer to this [Font Link](https://developer.apple.com/documentation/uikit/text_display_and_fonts/adding_a_custom_font_to_your_app) to add a custom font in your project.

******Create an enum in your constant file to ease the development*****
````
enum Fonts {
    static let AssistantRegular = "Assistant-Regular"
    static let AssistantSemiBold = "Assistant-SemiBold"
    static let AssistantLight = "Assistant-Light"
    static let AssistantExtraBold = "Assistant-ExtraBold"
    static let AssistantExtraLight = "Assistant-ExtraLight"
    static let AssistantBold = "Assistant-Bold"
}
````

### Color
For every project please a custom colour palette in your Xcode and export the .clr file and upload to your code repository.

To add a new palette in Xcode


****Create enum in your constant file for each colour. 
The naming should use the HEX.
````
enum Colors {
    static let purple_673AB7 = UIColor(red:103/255.0, green:58/255.0, blue:183/255.0, alpha:1.0)
}

````

