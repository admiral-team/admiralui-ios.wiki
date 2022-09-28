# Overview
A set of icons and fonts used in the AdmiralUIKit and AdmiralSwiftUI libraries. 
You can also use the AdmiralUIResources library separately in your project.

# Font
AdmiralUIResources uses the San Francisco Font
You can read more about it on the website https://developer.apple.com/fonts

Before using the library fonts, you need to register the fonts in the AppDelegate class in the didFinishLaunchingWithOptions function.
### Example:
```
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        FontFamily.registerAllCustomFonts()
        return true
    }
```

For the convenience of using font styles, access is implemented through the public enum FontFamily

### Example of using Fonts for UIKit
```
import UIKit
import AdmiralUIResources

class ViewController: UIViewController {

    @IBOutlet weak var lable: UILabel!
    @IBOutlet weak var icon: UIImageView!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        lable.font = AdmiralUIResources.FontFamily.SFProText.medium.font(size: 26)
        icon.image = AdmiralUIResources.Asset.Service.Outline.checkOutline.image
    }
}
```
<img width="301" alt="Снимок экрана 2022-09-28 в 21 03 26" src="https://user-images.githubusercontent.com/66259778/192855823-7442042c-b60a-4c12-8f84-8fb9a00be73d.png">

### Example of using Fonts for SwiftUI
```
struct ContentView: View {
    var body: some View {
        Text("Hello, world!")
           .font(SwiftUI.Font(AdmiralUIResources.FontFamily.SFProText.medium.font(size: 26)))
    }
}
```
<img width="301" alt="Снимок экрана 2022-09-28 в 21 05 44" src="https://user-images.githubusercontent.com/66259778/192856264-e5d01a95-378e-4c5a-95af-cad7a462cf9f.png">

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
```
import UIKit
import AdmiralUIResources

class ViewController: UIViewController {

    @IBOutlet weak var lable: UILabel!
    @IBOutlet weak var icon: UIImageView!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        lable.font = AdmiralUIResources.FontFamily.SFProText.medium.font(size: 26)
        icon.image = AdmiralUIResources.Asset.Service.Outline.checkOutline.image
    }
    
}
```
<img width="301" alt="Снимок экрана 2022-09-28 в 21 09 11" src="https://user-images.githubusercontent.com/66259778/192856891-b85dc2cb-0252-4f33-b56f-0fcf98169ed6.png">

### Example of using Symbols in SwiftUI
```
struct ContentView: View {
    var body: some View {
        HStack {
            Text("Hello, world!")
                .font(SwiftUI.Font(AdmiralUIResources.FontFamily.SFProText.medium.font(size: 26)))
            AdmiralUIResources.AssetSymbol.Service.Outline.check.image
                .font(.system(size: 22))
                .foregroundColor(.blue)
        }
    }
}
```
<img width="301" alt="Снимок экрана 2022-09-28 в 21 09 36" src="https://user-images.githubusercontent.com/66259778/192856958-3b52e2ac-e166-4f4b-845d-eb2681d6b254.png">
