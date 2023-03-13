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

  **3. Add Toggle to the `body` and set the background color of view. Then set current theme when toggle state changes:**
  ```swift
   var body: some View {
        ZStack {
            manager.theme.colors.backgroundAdditionalOne.swiftUIColor
            Toggle("", isOn: $switchMode)
                .onChange(of: switchMode) { value in
                    manager.theme = switchMode ? .dark : .light
                }
        }
   }
  ```

  ### final code:
  ```swift
  import AdmiralTheme
  import SwiftUI

  struct ContentView: View {

    @ObservedObject private var manager = Appearance.shared.swiftuiThemeManager
    @State private var switchMode = false

    var body: some View {
        ZStack {
            manager.theme.colors.backgroundAdditionalOne.swiftUIColor
            Toggle("", isOn: $switchMode)
                .onChange(of: switchMode) { value in
                    manager.theme = switchMode ? .dark : .light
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
  - Or call all `autoManage()` method in `viewDidLoad()`. This method subscribes all view hierarchy to observe theme changing. Be careful to use it because it may affect your performance.


  ```swift
  func apply(theme: AppTheme) {
     view.backgroundColor = theme.colors.backgroundAdditionalOne.uiColor
     switcher.apply(theme: theme)
  }
  ```

  **4) Add the `UISwitch` and update app theme when switcher flag `isOn` changes.**
  ```swift
  private lazy var switcher: UISwitch = {
    let switcher = UISwitch()
    switcher.translatesAutoresizingMaskIntoConstraints = false
    switcher.addTarget(self, action: #selector(self.changeSwitch), for: .valueChanged)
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

    private lazy var switcher: UISwitch = {
        let switcher = UISwitch()
        switcher.translatesAutoresizingMaskIntoConstraints = false
        switcher.addTarget(self, action: #selector(self.changeSwitch), for: .valueChanged)
        return switcher
    }()

    override func viewDidLoad() {
        super.viewDidLoad()
        addSubViews()
        setupContraints()
    }

    func apply(theme: AppTheme) {
        view.backgroundColor = theme.colors.backgroundAdditionalOne.uiColor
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

In this tutorial we explain the interaction between `Scheme` and component using the example of `CustomSwitch`.

<details>
  <summary>SwiftUI</summary>
  
  ###
  **Let's take a closer look at the scheme of `CustomSwitch` component:**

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

<img width="742" alt="Снимок экрана 2022-09-08 в 18 26 06" src="https://user-images.githubusercontent.com/100690555/189162578-f63817de-b5b1-4376-abaf-91f5953546a0.png">

**On the component side, we have a property that stores the `Scheme` through the `SchemeProvider`.**

In turn `SchemeProvider` - the object whose task is to store the `CustomSwitchScheme` and update it when it's needed.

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
 
 By default we set the `SchemeProvider` as `AppThemeSchemeProvider` because we want to update our component when `AppTheme` changes.

 This mechanism works because `AppThemeSchemeProvider` looks at theme change in `SwiftUIThemeManager`. Read more about `SwiftUIThemeManager`.
 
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
</details> 
<details>
  <summary>UIKit</summary>
  
  The mechanism of how `Schemes` interact with components in UIKit is not much different from SwiftUI.
  
  It is important to add that you can use your own colors and font when you create `Scheme` in SwiftUI or UIKit.

  ```swift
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
  ```
 
</details>

## Using custom colors and fonts for `AdmiralUI` components:

Imagine the situation where you dont want to use the defaults settings(colors or fonts) of component like `CustomSwitch`. 

In this tutorial we explain how to set custom visual settings of the component.

<details>
  <summary>SwiftUI</summary>


  There is two ways to do that:

   - Using `SchemeProvider`
   - Using `ManualSchemeProvider`
  
  Lets look at example with `SchemeProvider`:

  **1. Initialize the `CustomSwitchScheme` with needed colors and font:**

  ```swift
   init() {
        var scheme = CustomSwitchScheme(theme: .default)
        scheme.font = AFont(
           name: "SFProDisplay-Medium",
           family: "SF Pro Display",
           size: 22.0,
           weight: 500,
           letterSpacing: 0.0,
           textStyle: .title3
        )
        scheme.tintColor = AColor(color: .red)
        scheme.textColor = AColor(color: .black)
  }
  ```
  
  **2. Initialize the `SchemeProvider` with custom `CustomSwitchScheme`**

  `SchemeProvider` - the object whose task is to store the `CustomSwitchScheme` and update it when it's needed.
  
   By default we set the `SchemeProvider` as `AppThemeSchemeProvider` because we want to update our component settings when `AppTheme` changes. 

This mechanism works because `AppThemeSchemeProvider` looks at theme change in `SwiftUIThemeManager`. Read more about `AppThemeSchemeProvider`.
 
 In this situation we don't want use default `AdmiralTheme` updating mechanism, we want to control an updating of `CustomSwitch` whenever we want.

 **So, lets create the property of `SchemeProvider` and pass the created `CustomSwitchScheme` to it:** 

  ```swift
   @ObservedObject private var schemeProvider: SchemeProvider<CustomSwitchScheme>  
 
   init() {
        var scheme = CustomSwitchScheme(theme: .default)
        scheme.font = AFont(
           name: "SFProDisplay-Medium",
           family: "SF Pro Display",
           size: 22.0,
           weight: 500,
           letterSpacing: 0.0,
           textStyle: .title3
        )
        scheme.tintColor = AColor(color: .red)
        scheme.textColor = AColor(color: .black)
        schemeProvider = SchemeProvider<CustomSwitchScheme>(scheme: scheme)
  }
  ```

 **3. Add `SchemeProvider` to the initializer of `CustomSwitch`:**

 In any file you'd like to use `AdmiralSwiftUI` in, don't forget to import the framework with import `AdmiralSwiftUI`.

  ```swift
  var body: some View {
     ZStack {
       CustomSwitch(
          isOn: $switchMode,
          schemeProvider: schemeProvider
       )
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

    @ObservedObject private var schemeProvider: SchemeProvider<CustomSwitchScheme>
    @State private var switchMode = false

    init() {
        var scheme = CustomSwitchScheme(theme: .default)
        scheme.font = AFont(
           name: "SFProDisplay-Medium",
           family: "SF Pro Display",
           size: 22.0,
           weight: 500,
           letterSpacing: 0.0,
           textStyle: .title3
        )
        scheme.tintColor = AColor(color: .red)
        scheme.textColor = AColor(color: .black)
        schemeProvider = SchemeProvider<CustomSwitchScheme>(scheme: scheme)
    }

    var body: some View {
        ZStack {
            CustomSwitch(
                isOn: $switchMode,
                schemeProvider: schemeProvider
            )
        }
    }
  }
  ```

 ### Live example:
 <img src="https://user-images.githubusercontent.com/100690555/191956657-d64a6521-598b-4149-9052-46bf97ff9785.gif" width = "400" height = "650" align="middle">

**3. Add `SchemeProvider` to the initializer of `CustomSwitch`:**


  ```swift
   @ObservedObject private var schemeProvider: SchemeProvider<CustomSwitchScheme>  
 
   init() {
        var scheme = CustomSwitchScheme(theme: .default)
        scheme.font = AFont(
           name: "SFProDisplay-Medium",
           family: "SF Pro Display",
           size: 22.0,
           weight: 500,
           letterSpacing: 0.0,
           textStyle: .title3
        )
        scheme.tintColor = AColor(color: .red)
        scheme.textColor = AColor(color: .black)
        schemeProvider = SchemeProvider<CustomSwitchScheme>(scheme: scheme)
  }
  ```

The second way is to set custom parameters of scheme is using `ManualSchemeProvider`:

**1. Initialize `ManualSchemeProvider`:**

  ```swift
    @ObservedObject private var manualSchemeProvider = ManualSchemeProvider(
        scheme: CustomSwitchScheme(theme: .default)
    )
  ```

**2. Add `CustomSwitch` component to the body with created `ManualSchemeProvider`:**

  ```swift
    var body: some View {
        VStack {
            CustomSwitch(
                isOn: $toggle,
                schemeProvider: manualSchemeProvider
            )
        }
        .padding()
    }
  ```

**3. Update manualScheme provider when toggle changes:**

  ```swift
    var body: some View {
        VStack {
            CustomSwitch(
                isOn: $toggle,
                schemeProvider: manualSchemeProvider
            ).onChange(of: toggle) { _ in
                updateSwitcher()
            }
        }
        .padding()
    }

    private func updateSwitcher() {
        var switcherScheme = CustomSwitchScheme(theme: .default)
        switcherScheme.tintColor = AColor(color: .green)
        manualSchemeProvider.update(scheme: switcherScheme)
    }
  ```

**4. Final code:**
  ```swift
  import SwiftUI
  import AdmiralTheme
  import AdmiralSwiftUI

  struct ContentView: View {

    @ObservedObject private var manualSchemeProvider = ManualSchemeProvider(
        scheme: CustomSwitchScheme(theme: .default)
    )

    @State private var toggle = false

    var body: some View {
        VStack {
            CustomSwitch(
                isOn: $toggle,
                schemeProvider: manualSchemeProvider
            ).onChange(of: toggle) { _ in
                updateSwitcher()
            }
        }
        .padding()
    }

    private func updateSwitcher() {
        var switcherScheme = CustomSwitchScheme(theme: .default)
        switcherScheme.tintColor = AColor(color: .green)
        manualSchemeProvider.update(scheme: switcherScheme)
    }
  }
  ```

 ### Live example:
 <img src="https://user-images.githubusercontent.com/100690555/224618417-6d28a10b-b70d-4c44-866b-42531e289587.gif" width = "400" height = "750" align="middle">


</details>
<details>
  <summary>UIKit</summary>

  All components in `AdmiralUIKit` has public property of `Scheme` that contains visual settings of colors and fonts.
 
  Lets look at example:
  
  ```swift
  /// A control that offers a binary choice, such as On/Off.
  open class CustomSwitch: UISwitch, AnyAppThemable {

    // MARK: - Public Properties

    public var scheme = CustomSwitchScheme() {
        didSet { updateScheme() }
    }
  ...
  ```

  If you want to use your own colors and fonts to customize the `CustomSwitch`:

  **1. Recreate the `CustomSwitchScheme` and set your own colors and font:**

  ```swift
  private var customSwitchScheme: CustomSwitchScheme {
    var scheme = CustomSwitchScheme()
    scheme.font = AFont(
       name: "SFProDisplay-Medium",
       family: "SF Pro Display",
       size: 22.0,
       weight: 500,
       letterSpacing: 0.0,
       textStyle: .title3
    )
    scheme.tintColor = AColor(color: .red)
    scheme.textColor = AColor(color: .black)
    return scheme
  }
  ```
  
  **2. Set property of scheme with customSwitchScheme in `CustomSwitch` component:**

  In any file you'd like to use `AdmiralUIKit` in, don't forget to import the framework with import `AdmiralUIKit`.

  ```swift
  private var switcher: CustomSwitch = {
    let switcher = CustomSwitch()
    switcher.scheme = customSwitchScheme
    return switcher
  }()
  ```
  
  **Final code:**

  ```swift
  import AdmiralUIKit
  import AdmiralUIResources
  import AdmiralTheme
  import UIKit

  final class ViewControllers: UIViewController, AnyAppThemable {

    private var customSwitchScheme: CustomSwitchScheme {
        var scheme = CustomSwitchScheme()
        scheme.font = AFont(
           name: "SFProDisplay-Medium",
           family: "SF Pro Display",
           size: 22.0,
           weight: 500,
           letterSpacing: 0.0,
           textStyle: .title3
        )
        scheme.tintColor = AColor(color: .red)
        scheme.textColor = AColor(color: .black)
        return scheme
    }

    private lazy var switcher: CustomSwitch = {
        let switcher = CustomSwitch()
        switcher.scheme = customSwitchScheme
        switcher.translatesAutoresizingMaskIntoConstraints = false
        return switcher
    }()

    override func viewDidLoad() {
        super.viewDidLoad()
        addSubViews()
        setupContraints()
    }

    func apply(theme: AppTheme) {
        switcher.apply(theme: theme)
    }

    private func addSubViews() {
        view.addSubview(switcher)
    }

    private func setupContraints() {
        switcher.centerYAnchor.constraint(equalTo: view.centerYAnchor).isActive = true
        switcher.centerXAnchor.constraint(equalTo: view.centerXAnchor).isActive = true
    }

  }
  ```
  
 ### Live example:
 <img src="https://user-images.githubusercontent.com/100690555/191956657-d64a6521-598b-4149-9052-46bf97ff9785.gif" width = "400" height = "650" align="middle">
  

</details>

## Creating and extending `AppTheme`

`AppTheme` - the container that has list of colors and fonts.

All colors allocated in `ColorPalette` object, all fonts are in `FontPallete`. You can expand both by using mechanism of inheritance.

If you want to create your own `AppTheme` you should create `ColorPalette`, `FontPallete` and pass it in the initializer of custom `AppTheme`.

Lets look at example:

<details>
<summary>Example</summary>
  
  **1. Create an instance of ColorPalette and FontPalette:**
  ```swift
  final class CustomColorPalette: ColorPalette {

    let customColor: AColor

    init(customColor: AColor) {
        super.init(
            disabledAlpha: 0.5,
            backgroundAccent: AColor(hexString: "#FFFFFF"),
            backgroundAccentDark: AColor(color: .red),
            ...
        )
        self.customColor = customColor
    }
  }

  final class CustomColorPalette: FontPalette {

     let customFont: AFont

     init() {
        super.init(
            body1: AFont,
            body2: AFont,
            ...
        )
        self.customFont = .init(
            name: "SFProText-Medium",
            family: "SF Pro Text",
            size: 14,
            weight: 12,
            letterSpacing: 4,
            textStyle: .body
        )
    }
  ```

By default `AdmiralTheme` support four system app themes:
- `Dark`
- `Light`
- `SMEDark`
- `SMELight`

But you can create your own theme or expand an existing theme. Use the inheritance mechanism to expand the functionality `AppTheme`.


  **2. Create an instance of AppTheme with created CustomColorPalette and FontPalette:**
  ```swift

  final class CustomAppTheme: AppTheme {

    override init(
        id: AppTheme.ThemeIdentifier,
        displayName: String? = nil,
        colors: ColorPalette,
        fonts: FontPalette
    ) {
        super.init(id: id, colors: colors, fonts: fonts)
    }

    required init(from decoder: Decoder) throws {
        fatalError("init(from:) has not been implemented")
    }

  }
  ```

  **3. Add created custom AppTheme to your View::**
  ```swift
  struct ContentView: View {

    @ObservedObject private var schemeProvider = SchemeProvider(
        scheme: CustomScheme(
            theme: CustomAppTheme(
                id: "CustomAppTheme",
                colors: CustomColorPalette(),
                fonts: CustomFontPalette()
            )
        )
    )

    var body: some View {
        VStack {
            Image(systemName: "globe")
                .imageScale(.large)
                .foregroundColor(schemeProvider.scheme.bgColor.swiftUIColor)
            Text("Hello, world!")
        }
        .padding()
    }
  }
  ```
</details>

## Saving themes:

`AppTheme` support `Codable` protocol, it means that you can store it as you wish(UserDefaults, CoreData and etc).

If you do not want to implement your theme save mechanism, then you can use [AppThemeUserDefaultsStorage](https://github.com/admiral-team/admiralui-ios/blob/develop/Source/AdmiralTheme/Classes/CoreFoundation/ThemeStorage/AppThemeStorage.swift) that allow you to save, remove and select themes.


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

<details>
<summary>The struct of SwiftUI theming mechanism in AdmiralTheme:</summary>

  ```mermaid
  graph TD;
      Component --> SchemeProvider;
      SchemeProvider --> Component;
      SchemeProvider --> Scheme;
      Scheme --> AppTheme;
      AppTheme -->ColorPalette;
      ColorPalette --> AColor;
      FontPalette --> AFont;
      AppTheme -->FontPalette;

      Appearance --> SwiftUIThemeManager;
      SchemeProvider --> SwiftUIThemeManager;
      SwiftUIThemeManager --> AppTheme;
  
  ```
</details>

<details>
  <summary>The struct of UIKit theming mechanism in AdmiralTheme:</summary>

  ```mermaid
   graph TD;
      Component --> AnyAppThemable;
      AnyAppThemable --> Component;
      Component --> Scheme; 
      Scheme --> AppTheme;
      AppTheme -->ColorPalette;
      ColorPalette --> AColor;
      FontPalette --> AFont;
      AppTheme -->FontPalette;
      AnyAppThemable --> UIKitThemeManager;
      UIKitThemeManager --> AnyAppThemable;
 
      Appearance --> UIKitThemeManager;
      UIKitThemeManager --> AppTheme;
   ```
</details>