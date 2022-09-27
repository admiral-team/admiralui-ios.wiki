# Overview
A set of icons and fonts used in the AdmiralUIKit and AdmiralSwiftUI libraries. 
You can also use the AdmiralUIResources library separately in your project.

# Font
AdmiralUIResources uses the San Francisco Font
You can read more about it on the website https://developer.apple.com/fonts

Before using the library fonts, you need to register the fonts in the AppDelegate class in the didFinishLaunchingWithOptions function.
### Example:
<img width="1153" alt="Снимок экрана 2022-09-23 в 18 11 18" src="https://user-images.githubusercontent.com/66259778/192610863-1d8a3c5c-8397-43cf-8162-be8b8dd8f810.png">

For the convenience of using font styles, access is implemented through the public enum FontFamily
### Example:
<img width="1165" alt="Снимок экрана 2022-09-27 в 21 29 57" src="https://user-images.githubusercontent.com/66259778/192611141-51b4accd-71c0-4978-a3f0-0c67a789829a.png">

### Example of using fonts for UIKit
<img width="429" alt="Снимок экрана 2022-09-27 в 21 41 18" src="https://user-images.githubusercontent.com/66259778/192611755-0ccd28de-82e3-4b35-a0a2-8b9da9c26b70.png">

<img width="341" alt="Снимок экрана 2022-09-27 в 22 03 06" src="https://user-images.githubusercontent.com/66259778/192613548-b548f6f8-e888-4172-a56d-2aeb361341a3.png">

### Example of using fonts for SwiftUI

<img width="1108" alt="Снимок экрана 2022-09-27 в 22 26 02" src="https://user-images.githubusercontent.com/66259778/192617780-482fc708-d7e8-4bc8-89e3-93ef2f4545f9.png">


## Asset
Enum содержащий наборы картинок по категориям: Category, Communication, Documents, Finance, Location, Redact, Security, Service, System
<br>
Каждая картинка представлена в двух видах: Outline и Solid
<br>
Пример создания изображения из Assets для UIKit и SwiftUI
<img width="536" alt="Снимок экрана 2022-08-23 в 15 28 29" src="https://user-images.githubusercontent.com/66259778/186159687-3baff232-61a6-4333-a155-9a4919dd9cf3.png">
<img width="457" alt="Снимок экрана 2022-08-23 в 15 35 58" src="https://user-images.githubusercontent.com/66259778/186159746-61fdc567-5389-44fd-bde3-7fc742067041.png">

## AssetSymbol
Enum содержащий наборы символов по категориям: System, Service, Security, Location, Finance, Documents, Communication, Category
<br>
Каждая картинка представлена в двух видах: Outline и Solid
<br>
Пример создания изображения из Assets для SwiftUI
<img width="362" alt="Снимок экрана 2022-08-23 в 15 42 07" src="https://user-images.githubusercontent.com/66259778/186160781-e45861bc-277a-4f0a-9f32-9f3e567046b3.png">
