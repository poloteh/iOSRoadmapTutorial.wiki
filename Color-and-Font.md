### Font
Please refer to this [Font Link](https://developer.apple.com/documentation/uikit/text_display_and_fonts/adding_a_custom_font_to_your_app) to add a custom font in your project.

The font should appear in the selection, if not please restart your Xcode

![Screenshot 2019-04-30 at 6 02 50 PM](https://user-images.githubusercontent.com/12995269/56955397-da562300-6b73-11e9-9ddb-bb1e241b90e1.png)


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
For every project please a custom color palette in your Xcode and export the .clr file and upload to your code repository.

Find your newly added color palette in ~/Library/Colors

To add a new palette in Xcode, open storyboard and tap any color setting, a colors tab will pop up,  tap the setting button in the color palette(third tab) to add a new color palette.

![Screenshot 2019-04-30 at 6 03 27 PM](https://user-images.githubusercontent.com/12995269/56955409-e17d3100-6b73-11e9-822b-84e7f1c2c9f6.png)

Click add or minus button to add or delete a color. **Use the HEX as the naming of the color.**

![Screenshot 2019-04-30 at 6 19 27 PM](https://user-images.githubusercontent.com/12995269/56955733-c828b480-6b74-11e9-84bf-8fa18435e5a0.png)

**Create enum in your constant file for each color.**

The naming should same as in color palette to avoid confusion
````
enum Colors {
    static let purple_673AB7 = UIColor(red:103/255.0, green:58/255.0, blue:183/255.0, alpha:1.0)
}

````
## Example

[Example Project](https://github.com/poloteh/colorAndFont)