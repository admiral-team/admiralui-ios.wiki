## Overview

**AdmiralTheme** - the framework that responsible for dynamic change app theming. At the same time, you can dynamically change not only colors, but also fonts.

**Advantages**:
- Supports any number of themes, including dark and light
- Support mechanism of standard theme change and manual
- More than 10+ custom colors and fonts for each theme
- Easy theme change setup
- Possibility of custom settings for changing the theme for each ui element
- Theme storage

## Setup:
<details>
  <summary>SwiftUI</summary>
  
  ###
  **1. import AdmiralTheme in your file.**
  ### code:
  ```swift
    import AdmiralTheme
  ```
  **2. Create an @Environment(\.colorScheme) property to observe the app change theming and add onChange(:) method**
  ### code:
  ```swift
    @Environment(\.colorScheme) var colorScheme
  ```
  **3. Add theme manager Appearance.shared.swiftuiThemeManager that is ObservableObject**
  ### code:
  ```swift
    @ObservedObject private var themeManager = Appearance.shared.swiftuiThemeManager
  ```
  **4. Add an example to the body that contains a background color, text color and text background color**
  ### code:
  ```swift
    ZStack {
            themeManager.theme.colors.backgroundAccentDark.swiftUIColor
            VStack {
                Text("Hello world")
                    .padding()
                    .background(themeManager.theme.colors.backgroundAdditionalOne.swiftUIColor)
                    .foregroundColor(themeManager.theme.colors.textPrimary.swiftUIColor)
            }
    }
  ```
  **5. Change theme manager when app theme changing: **
  ### code:
  ```swift
    var body: some View {
        ZStack {
            themeManager.theme.colors.backgroundAccentDark.swiftUIColor
            VStack {
                Text("Hello world")
                    .padding()
                    .background(themeManager.theme.colors.backgroundAdditionalOne.swiftUIColor)
                    .foregroundColor(themeManager.theme.colors.textPrimary.swiftUIColor)
            }
        }
        .onChange(of: colorScheme) {
            themeManager.theme = $0 == .dark ? .dark : .light
        }
    }
  ```
  ### final code:
  ```swift
  import AdmiralTheme
  import AdmiralSwiftUI
  import AdmiralUIResources
  import SwiftUI

struct ContentView: View {

    @Environment(\.colorScheme) var colorScheme
    @ObservedObject private var themeManager = Appearance.shared.swiftuiThemeManager

    var body: some View {
        ZStack {
            themeManager.theme.colors.backgroundAccentDark.swiftUIColor
            VStack {
                Text("Hello world")
                    .padding()
                    .background(themeManager.theme.colors.backgroundAdditionalOne.swiftUIColor)
                    .foregroundColor(themeManager.theme.colors.textPrimary.swiftUIColor)
            }
        }
        .onChange(of: colorScheme) {
            themeManager.theme = $0 == .dark ? .dark : .light
        }
    }

}
  ```
**Here is an example of changing an app theme:**

<table>
  <tr>
     <td>
       <p>**The dark theme**</p>
       <img src = "https://user-images.githubusercontent.com/100690555/190967125-648c1b35-8a18-4cca-8781-3f1817b0ec73.png"/>
     </td>
     <td>
        <p>**The light theme**</p> 
        <img src = "https://user-images.githubusercontent.com/100690555/190967159-8ceaed10-9bb8-413e-b1eb-e9d767089477.png"/>
     </td>
  </tr>
</table>

</details>
<details>
  <summary>UIKit</summary>
  
  ### 
  **1. import AdmiralTheme in AppDelegate.**
  ### Code example
  ```swift
    import AdmiralTheme
  ```
  **2. Сall Appearance.prepare() in AppDelegate method to register all fonts.**
  ### Code example
  ```swift
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) ->  Bool {
        Appearance.prepare()
        return true
    }
  ```

  **3) Add `ThemesRepostory.default.initialConfiguration()` method to initialize themes in storage**
  ### Code example
  ```swift
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) ->  Bool {
        Appearance.prepare()
        ThemesRepostory.default.initialConfiguration()
        return true
    }
  ```

  **4) Add AnyAppThemable Protocol to your UIViewController and call func apply(theme: AppTheme) to update your view when app theme changes**
  ### Code example
  ```swift
    class MainViewController: UIViewController, AnyAppThemable {
        func apply(theme: AppTheme) {
           primaryButton.apply(theme: theme)
        }
    }
  ```
  **5) Add PrimaryButton from AdmiralUIKit and add it to the view.**
   ### Code example
  ```swift
   let primaryButton: PrimaryButton = {
     let button = PrimaryButton(frame: CGRect(x: 0, y: 0, width: 100, height: 50))
     button.translatesAutoresizingMaskIntoConstraints = false
     button.setTitle("Primary Button", for: .normal)
     return button
   }()
  ```
  
 ### Live Example:
 <table>
  <tr>
     <td>
       <p>The dark theme</p>
       <img src = "https://user-images.githubusercontent.com/100690555/191282817-186e6fbf-9f0f-4083-9987-b440632a3073.png"/>
     </td>
     <td>
        <p>The light theme</p> 
        <img src = "https://user-images.githubusercontent.com/100690555/191282840-bf7a7f97-9ed1-4b1a-a568-692bba198de1.png"/>
     </td>
  </tr>
</table>
</details>

## Customization of views by using `AdmiralTheme` mechanism:
<details>
  <summary>SwiftUI</summary>
  
  ###
  1) Create the `scheme`. What is `scheme` ? `Scheme` - is a struct that contains a number of visual parameters for fonts and colors from `AppTheme`.
<img width="742" alt="Снимок экрана 2022-09-08 в 18 26 06" src="https://user-images.githubusercontent.com/100690555/189162578-f63817de-b5b1-4376-abaf-91f5953546a0.png">

  ### code:
  ```swift
    struct SwiftUIContentViewScheme: AppThemeScheme {
        let backgroundColor: AColor
        let textColor: AColor

        init(theme: AppTheme) {
          backgroundColor = theme.colors.backgroundAccent
          textColor = theme.colors.textPrimary
        }
    }
  ```
  
  2) Add the `SchemeProvider` which is an @ObservableObject. Then set `SwiftUIContentViewScheme` to the schemeProvider to observe all changes.
  ### code:
  ```swift
  @ObservedObject private var schemeProvider = AppThemeSchemeProvider<SwiftUIContentViewScheme>()
  ```
  
  3) Set text color and background color from schemeProvider
  ### code:
  ```swift
  var body: some View {
        let scheme = schemeProvider.scheme
        ZStack {
            scheme.backgroundColor.swiftUIColor
            VStack {
                Text("Hello world")
                    .padding()
                    .foregroundColor(scheme.textColor.swiftUIColor)
            }
        }
    }
  ```

  ### final code:
 ```swift
 import AdmiralTheme
 import AdmiralSwiftUI
 import AdmiralUIResources
 import SwiftUI

 struct SwiftUIContentViewScheme: AppThemeScheme {
        let backgroundColor: AColor
        let textColor: AColor

        init(theme: AppTheme) {
          backgroundColor = theme.colors.backgroundAccentDark
          textColor = theme.colors.textPrimary
        }
 }

 struct ContentView: View {

    @ObservedObject private var schemeProvider = AppThemeSchemeProvider<SwiftUIContentViewScheme>()

    var body: some View {
        let scheme = schemeProvider.scheme
        ZStack {
            scheme.backgroundColor.swiftUIColor
            VStack {
                Text("Hello world")
                    .padding()
                    .foregroundColor(scheme.textColor.swiftUIColor)
            }
        }
    }

}
 ``` 
  ### live example:
 <img width="300" height = "500" alt="" src="https://user-images.githubusercontent.com/100690555/191303048-70cb7169-b7bb-444d-b583-3c42715083f1.png">
</details> 
<details>
  <summary>UIKit</summary>
  You can create your own `Scheme` and use it in your `UIViewController`

  **1) Subscribe your `UIViewController` to `AnyAppThemable` protocol**  
  ### code:
  ```swift
  class ViewController: UIViewController, AnyAppThemable {}
  ```

  **2) Create custom scheme**  
  ### code:
  ```swift
  struct ScreenScheme: AppThemeScheme {
    let backgroundColor: AColor
    let textLabelColor: AColor
    let textFont: AFont

    init(theme: AppTheme = .default) {
        backgroundColor = theme.colors.backgroundAccent
        textLabelColor = theme.colors.textError
        textFont = theme.fonts.body1
    }
  }
  ```

  **You can also setup colors and fonts whatever you want:**
  ### code:
  ```swift
  struct ScreenScheme: AppThemeScheme {
    let backgroundColor: AColor
    let textLabelColor: AColor
    let textFont: AFont

    init(theme: AppTheme = .default) {
        backgroundColor = AColor(color: .gray)
        textLabelColor = AColor(color: .black)
        textFont = AFont(
            name: "SFProDisplay-Medium",
            family: "SF Pro Display",
            size: 22.0,
            weight: 500,
            letterSpacing: 0.0,
            textStyle: .title3
        )
    }
  }
  ```

  **3) Call apply `apply(theme: AppTheme)` method and setup your views**  
  ### code:
  ```swift
  func apply(theme: AppTheme) {
    let scheme = ScreenScheme(theme: theme)
    view.backgroundColor = scheme.backgroundColor.uiColor
    label.font = scheme.textFont.uiFont
    label.textColor = scheme.textLabelColor.uiColor
  }
  ```

  ### final code:
  ```swift
   import AdmiralUIKit
   import AdmiralUIResources
   import AdmiralTheme
   import UIKit

   struct ScreenScheme: AppThemeScheme {
       let backgroundColor: AColor
       let textLabelColor: AColor
       let textFont: AFont

       init(theme: AppTheme = .default) {
           backgroundColor = theme.colors.backgroundAccent
           textLabelColor = theme.colors.textError
           textFont = theme.fonts.body1
       }
   }

   struct CustomScheme: AppThemeScheme {
       let backgroundColor: AColor
       let textLabelColor: AColor
       let textFont: AFont

       init(theme: AppTheme = .default) {
           backgroundColor = AColor(color: .gray)
           textLabelColor = AColor(color: .black)
           textFont = AFont(
               name: "SFProDisplay-Medium",
               family: "SF Pro Display",
               size: 22.0,
               weight: 500,
               letterSpacing: 0.0,
               textStyle: .title3
           )
       }
   }

   class ViewController: UIViewController, AnyAppThemable {

       private let label: UILabel = {
           let label = UILabel()
           label.translatesAutoresizingMaskIntoConstraints = false
           label.text = "Some Label"
           return label
       }()

       override func viewDidLoad() {
           super.viewDidLoad()
           addSubViews()
           setupContraints()
           apply(theme: Appearance.shared.theme)
       }

       func apply(theme: AppTheme) {
           let scheme = ScreenScheme(theme: theme)
           view.backgroundColor = scheme.backgroundColor.uiColor
           label.font = scheme.textFont.uiFont
           label.textColor = scheme.textLabelColor.uiColor
       }

       private func addSubViews() {
           view.addSubview(label)
       }

       private func setupContraints() {
           label.centerYAnchor.constraint(equalTo: view.centerYAnchor).isActive = true
           label.centerXAnchor.constraint(equalTo: view.centerXAnchor).isActive = true
       }
   }
  ```
 ### Live Example:
 <table>
  <tr>
     <td>
       <p>The ScreenTheme</p>
       <img src = "https://user-images.githubusercontent.com/100690555/191365748-aea4cbc1-a6f2-4556-b99a-3a8d94c08a17.png"/>
     </td>
     <td>
        <p>The CustomScheme</p> 
        <img src = "https://user-images.githubusercontent.com/100690555/191365556-604700ef-7cb9-45c2-b638-18c3596e6783.png"/>
     </td>
  </tr>
</table>

</details>

## `AdmiralUI` components customization:
Imagine the situation if you dont want to use the defaults settings(colors or fonts) of component like `PrimaryButtonStyle`. In this example we explain how to set custom visual settings of component.
<details>
  <summary>SwiftUI</summary>
  
  ###
  Use `SchemeProvider` if you want to use your own colors and fonts for component. Lets create an example of `PrimaryButton`.

  **1) Initialize the custom PrimaryButtonScheme**
  ### code:
  ```swift
  private var buttonScheme: PrimaryButtonScheme {
     var scheme = PrimaryButtonScheme(theme: .default)
     scheme.buttonBackgroundColor.set(parameter: AColor(color: .purple), for: .normal)
     scheme.buttonBackgroundColor.set(parameter: AColor(color: .green), for: .highlighted)
     scheme.buttonBackgroundColor.set(parameter: AColor(color: .yellow), for: .disabled)
     
     scheme.textColor.set(parameter: AColor(color: .white), for: .normal)
     scheme.textColor.set(parameter:  AColor(color: .white).withAlpha(0.5), for: .disabled)
     return scheme
  }
  ```
  
  **2) Add the `SchemeProvider` with custom `PrimaryButtonScheme` to the `PrimaryButtonStyle` initializer:**
  ### code:
  ```swift
  Button(
    action: {},
    label: { Text("some scheme")}
  ).buttonStyle(
    PrimaryButtonStyle(
      isLoading: .constant(false),
      sizeType: .medium,
      schemeProvider: SchemeProvider<PrimaryButtonScheme>(scheme: buttonScheme)
    )
  )
  ```

 ### Live Example:
 <table>
  <tr>
     <td>
       <p><strong>The original PrimaryButton</strong></p>
       <img src = "https://user-images.githubusercontent.com/100690555/191356450-b3f30a49-3fe1-43f6-bfc0-769928cd4337.png"/>
     </td>
     <td>
        <p><strong>The custom PrimaryButton</strong></p> 
        <img src = "https://user-images.githubusercontent.com/100690555/191356533-361cc083-244c-4414-b510-67f3687fff16.png"/>
     </td>
  </tr>
</table>
</details>
<details>
  <summary>UIKit</summary>
</details>

## How to create custom `AppTheme`?
<details>
  <summary>SwiftUI</summary>
</details>
<details>
  <summary>UIKit</summary>
</details>

## How to store custom `AppTheme`?
<details>
  <summary>SwiftUI</summary>
</details>
<details>
  <summary>UIKit</summary>
</details>

## Glossary of terms:

* `Scheme` - the number of visual settings for view. Its include font, color settings.
* `ColorPallete` - the public class that include a list of colors. 
* `FontPalette` - the public class that include a list of fonts with settings like name, family, size, letterSpacing and textStyle.
* `Theme` - the object that include `ColorPallete`, `FontPalatte`. The example of 'Theme' is `SMELight`.

## Glossary of public struct and classes:

* `AppThemeScheme` - the public protocol that accepts `AppTheme` which gives an access to **ColorPalette** and **FontPalette**
* `AppTheme` - the public class that has **ColorPalette**, **FontPalette** and access to current app theme(**Light, Dark, SMELight, SMEDark**) 
* `AFont` - the public class that present a font with options like name, family, size, letterSpacing and textStyle. 
* `AColor` - the public struct that present a color with available information to use it in `AdmiralSwiftUI` or `AdmiralUIKit`


All components in `AdmiralUI` have default scheme(_class_ or _struct_) that control visual parameters of view. <br>
Every scheme conform to `AppThemeScheme` _protocol_ that used in `ThemeProviders` which controls resetting a scheme when application calling a theme change. <br>


