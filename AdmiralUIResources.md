# Overview
A set of icons and fonts used in the AdmiralUIKit and AdmiralSwiftUI libraries. 
You can also use the AdmiralUIResources library separately in your project.

# Font
AdmiralUIResources uses the San Francisco Font
You can read more about it on the website https://developer.apple.com/fonts

Before using the library fonts, you need to register the fonts in the AppDelegate class in the didFinishLaunchingWithOptions function.
### Example:
```
@State private var selectionItem = 0
 
VStack(alignment: .center, spacing: LayoutGrid.tripleModule * 3) {
     LinerPageControll(currentPage: $selectionItem, numberOfPages: -5, displayedItems: 5)
     
     SwiftUI.Button {
         selectionItem += 1
     } label: {
         HStack {
             Text("Next")
             AdmiralUIResources.AssetSymbol.System.Outline.arrowRight.image
         }
     }
     .buttonStyle(PrimaryButtonStyle(isLoading: .constant(false), sizeType: .small))
 }
```
<img width="1153" alt="Снимок экрана 2022-09-23 в 18 11 18" src="https://user-images.githubusercontent.com/66259778/192610863-1d8a3c5c-8397-43cf-8162-be8b8dd8f810.png">
```
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        FontFamily.registerAllCustomFonts()
        return true
    }
```

For the convenience of using font styles, access is implemented through the public enum FontFamily
### Example:
<img width="1165" alt="Снимок экрана 2022-09-27 в 21 29 57" src="https://user-images.githubusercontent.com/66259778/192611141-51b4accd-71c0-4978-a3f0-0c67a789829a.png">

### Example of using Fonts for UIKit
<img width="1734" alt="Снимок экрана 2022-09-27 в 22 30 58" src="https://user-images.githubusercontent.com/66259778/192618617-80c3d619-bc18-443a-a68d-232e39bd43c5.png">

### Example of using Fonts for SwiftUI

<img width="1108" alt="Снимок экрана 2022-09-27 в 22 26 02" src="https://user-images.githubusercontent.com/66259778/192617780-482fc708-d7e8-4bc8-89e3-93ef2f4545f9.png">


# Asset & Symbols
There are two types of images in the AdmiralUIResources library: Images and Symbols
Images - standard sets of icon images in pdf format
Symbols - icons of the SFSymbols format, can be integrated into the San Francisco Font. The image depends on the font size and font style.

All icons are presented in two types Outline and Solid
Images are divided into thematic sections:
<img width="226" alt="Снимок экрана 2022-09-28 в 17 04 19" src="https://user-images.githubusercontent.com/66259778/192800018-98977851-b057-41df-893f-b7696bb419e2.png">

**System Icons:** A set of icons that are used to indicate basic actions, such as editing, deleting, personal account, navigation interface elements and more.

**Service Icons:** A set of icons that are used to indicate statuses, informers, signs.

**Category Icons:** A set of icons that are used to denote various categories often encountered when working with online services, such as ATMs, PFMs, graphic signs and more.

**Documents Icons:** A set of icons that are used to indicate different types of documents, document formats and signatures.

**Security Icons:** A set of icons that are used to indicate data security elements, such as PIN codes, passwords and keys.

**Finance Icons:** A set of icons that are used to indicate currencies, accounts, bank cards.

**Communication Icons:** A set of icons that are used to indicate communication elements.

**Location Icons:** A set of icons that are used to indicate locations, maps, and addresses.

**Redact Icons:** A set of icons that are used to designate editing tools for documents, texts and tables.

For the convenience of using Asset & Symbols, access is implemented through the public enum Assets and enum AssetSymbol. 
The enum is generated using SwiftGen. Learn more https://github.com/SwiftGen/SwiftGen

### Example of using Images in UIKit
<img width="1208" alt="Снимок экрана 2022-09-28 в 16 19 43" src="https://user-images.githubusercontent.com/66259778/192814975-ab5f4b32-7fcc-450d-8cd3-64f67a654870.png">

### Example of using Symbols in SwiftUI
<img width="1106" alt="Снимок экрана 2022-09-28 в 16 48 58" src="https://user-images.githubusercontent.com/66259778/192815157-5cd58e4e-571d-4409-ba5f-c54359c351ca.png">
