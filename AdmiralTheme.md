## Overview

**AdmiralTheme** - the framework that responsible for dynamic change app theming. At the same time, you can dynamically change not only colors, but also fonts.

**Advantages**:
- Supports any number of themes, including dark and light
- Support mechanism of standard theme change and manual
- More than 10+ custom colors and fonts for each theme
- Easy theme change setup
- Possibility of custom settings for changing the theme for each ui element
- Theme storage

## Theming setup:
<details>
  <summary>SwiftUI</summary>

  ###
  **1. Import `AdmiralTheme`**
  
  In any file you'd like to use `AdmiralTheme` in, don't forget to import the framework with import `AdmiralTheme`.

  ```swift
    import AdmiralTheme
  ```
  **2. Add property of theme manager on the root view for observing change theme and refreshing all hierarchy views.** 
  
  Important to mention that we get theme managers through the `Appearance` which is main point of theming access. Read more about `Appearance`
  ```swift
    @ObservedObject private var themeManager = Appearance.shared.swiftuiThemeManager
  ```

  **3. Add `CustomSwitch` component to the `body` and don't forget to import `AdmiralSwiftUI`. Then set the background color of view and set current theme when toggle state changes:**
  ```swift

   @State private var switchMode = false

   var body: some View {
       ZStack {
            manager.theme.colors.backgroundAdditionalOne.swiftUIColor
            CustomSwitch(isOn: $switchMode)
                .onChange(of: switchMode) { mode in
                    manager.theme = mode ? .dark : .light
                }
        }
   }
  ```

  ### final code:
  ```swift
import AdmiralTheme
import AdmiralSwiftUI
import SwiftUI

struct ContentView: View {

    @ObservedObject private var manager = Appearance.shared.swiftuiThemeManager
    @State private var switchMode = false

    var body: some View {
        ZStack {
            manager.theme.colors.backgroundAdditionalOne.swiftUIColor
            CustomSwitch(isOn: $switchMode)
                .onChange(of: switchMode) { mode in
                    manager.theme = mode ? .dark : .light
                }
        }
    }

}
  ```
**Live example:**

<img src="https://user-images.githubusercontent.com/100690555/191722177-e8fa0784-fe1e-4709-b00a-19aab0ade00b.gif" width = "400" height = "650" align="middle">

</details>
<details>
  <summary>UIKit</summary>
  
  ### 
  **1. Import `AdmiralTheme`**
 
  In any file you'd like to use `AdmiralTheme` in, don't forget to import the framework with import `AdmiralTheme`.
 
  ```swift
    import AdmiralTheme
  ```

  **2. Add `AnyAppThemable` protocol to your `UIViewController` for observing app theme changing**

  Important to mention that `AppTheme` - is a container that has list of colors and fonts. 
 
  `AdmiralUI` supports four system themes - `Light`, `Dark`, `SMELight` and `SMEDark`.
   
  You can create your own `AppTheme` or add more functionality to existing theme. Read more about `AppTheme`

  ```swift
    class MainViewController: UIViewController, AnyAppThemable {}
  ```

  **3. Add `apply(theme: AppTheme)` method to update the visual settings of your view when app theme change**
  
  Remember that there is two ways to update settings of your view when app theme changes:
  - Call `apply(theme: AppTheme)` method which you should use if you want to update views settings through hierarchy.
  - Or call all `autoManage()` method in `viewDidLoad()`. This method subscribes all view hierarchy to observe theme changing. Be careful
to use it because it may affect your performance.

  ```swift
  func apply(theme: AppTheme) {
     view.backgroundColor = theme.colors.backgroundAdditionalOne.uiColor
     switcher.apply(theme: theme)
  }
  ```

  **4) Add the `CustomSwitch` component from `AdmiralUIKit` and update app theme when switcher flag `isOn` changes.**
  ```swift
  private lazy var switcher: CustomSwitch = {
     let switcher = CustomSwitch()
     switcher.isOn = false
     switcher.translatesAutoresizingMaskIntoConstraints = false 
     switcher.addTarget(self, action: #selector(changeSwitch(_:)), for: .valueChanged)
     return switcher
  }()

  @objc private func changeSwitch(_ switchView: UISwitch) {
     Appearance.shared.theme = switchView.isOn ? .light : .dark
     apply(theme: Appearance.shared.theme)
  }
  ```

  ### final code:
  ```swift  
  final class ViewController: UIViewController, AnyAppThemable {

    private lazy var switcher: CustomSwitch = {
        let switcher = CustomSwitch()
        switcher.isOn = false
        switcher.translatesAutoresizingMaskIntoConstraints = false
        switcher.addTarget(self, action: #selector(changeSwitch(_:)), for: .valueChanged)
        return switcher
    }()

    override func viewDidLoad() {
        super.viewDidLoad()
        addSubViews()
        setupContraints()
    }

    func apply(theme: AppTheme) {
        view.backgroundColor = theme.colors.backgroundAdditionalOne.uiColor
        switcher.apply(theme: theme)
    }

    private func addSubViews() {
        view.addSubview(switcher)
    }

    private func setupContraints() {
        switcher.centerYAnchor.constraint(equalTo: view.centerYAnchor).isActive = true
        switcher.centerXAnchor.constraint(equalTo: view.centerXAnchor).isActive = true
    }

    @objc private func changeSwitch(_ switchView: UISwitch) {
        Appearance.shared.theme = switchView.isOn ? .light : .dark
        apply(theme: Appearance.shared.theme)
    }
  }
  ```
**Live example:**

<img src="https://user-images.githubusercontent.com/100690555/191722177-e8fa0784-fe1e-4709-b00a-19aab0ade00b.gif" width = "400" height = "650" align="middle">
</details>

## Implementation example of `Schemes` in `UIKit` and `SwiftUI`:

`Scheme` - the container that has visual settings of colors and fonts that allow you to customize component.

 The main reason why we introduced `Scheme` is the separation of logic and visual settings.
 
 <img width="742" alt="Снимок экрана 2022-09-08 в 18 26 06" src="https://user-images.githubusercontent.com/100690555/189162578-f63817de-b5b1-4376-abaf-91f5953546a0.png">

In this tutorial we explain the interaction between `Scheme` and component using the example of `CustomSwitch`.

<details>
  <summary>SwiftUI</summary>
  
  ###
  **. Let's take a closer look at the scheme of `CustomSwitch` component:**

  ```swift
  public struct CustomSwitchScheme: AppThemeScheme  {
    public var font: AFont
    public var tintColor: AColor
    public var textColor: AColor

    public init(theme: AppTheme = .default) {
        font = theme.fonts.body1
        tintColor = theme.colors.elementAccent
        textColor = theme.colors.textPrimary
    }
}
  ```
  
**Every scheme in `AdmiralUI` components support `AppThemeScheme` protocol.** 

The purpose of this protocol is to require subscribers to support the initializer with given `AppTheme`. 

Next, inside the body of the initializer, we put down the appropriate colors and fonts settings for our properties from `AppTheme`.

On the component side, we have a property that stores the `Scheme` through the `SchemeProvider`.

In turn `SchemeProvider` - the object whose task is to store the `CustomSwitchScheme` and update it when `AppTheme` changes.

  ```swift
    public struct CustomSwitch: View {

    // MARK: - Private Properties
    
    @ObservedObject private var schemeProvider: SchemeProvider<CustomSwitchScheme>
    
    // MARK: - Initializer
    
    public init(
        ...
        schemeProvider: SchemeProvider<CustomSwitchScheme> = AppThemeSchemeProvider<CustomSwitchScheme>()
    ) {
        self.schemeProvider = schemeProvider
    }
  ```
 
 By default we set the `SchemeProvider` as `AppThemeSchemeProvider` because we want to update our component settings when `AppTheme` changes.
 
 But you can create your own `SchemeProvider` with custom `Scheme` and pass it in the initializer of the component. Read more about `SchemeProvider`.
 
 **Finally we set the properties of `CustomSwitch` with given `CustomSwitchScheme` settings:**

  ```swift
  public func makeBody(configuration: Self.Configuration) -> some View {
    Toggle(configuration)
       .foregroundColor(schemeProvider.scheme.textColor.swiftUIColor)
       .font(schemeProvider.scheme.font.swiftUIFont)
       .toggleStyle(
          SwitchToggleStyle(
            tint: schemeProvider.scheme.tintColor.swiftUIColor
          )
       )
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


