**AdmiralTheme** - the framework that corresponds to change color app theme and visual settings of components like fonts, colors and other parameters

All components in `AdmiralUI` have default scheme(_class_ or _struct_) that control visual parameters of view. <br>
Every scheme conform to `AppThemeScheme` _protocol_ that used in ThemeProviders which controls resetting a scheme when application calling a theme change. <br>
In other words:<br>

<img width="742" alt="Снимок экрана 2022-09-08 в 18 26 06" src="https://user-images.githubusercontent.com/100690555/189162578-f63817de-b5b1-4376-abaf-91f5953546a0.png">


Lets look at example: <br>
```
import SwiftUI
import AdmiralTheme
import AdmiralUIResources

@available(iOS 14.0.0, *)
public struct CustomSwitchScheme: AppThemeScheme  {

    // MARK: - Public Properties

    /// The font 
    public let font: AFont
    /// The tint color 
    public let tintColor: AColor
    /// The text color 
    public let textColor: AColor

    // MARK: - Initializer

    public init(theme: AppTheme = .default) {
        font = theme.fonts.body1
        tintColor = theme.colors.elementAccent
        textColor = theme.colors.textPrimary
    }
    
}
```

**1)You can use default scheme of component. Just import control or view from `AdmiralSwiftUI` or `AdmiralUIKit` and use it.**
```
import SwiftUI
import AdmiralSwiftUI

struct ContentView: View {    
    var body: some View {
        TwoTitlePrimaryButton(leftText: "08.06.20 — 14.08.20", rightText: "Select", action: {})
    }
}
```
**2) You can create your own scheme in your scope and change the parameters when its needed.**
```
import SwiftUI
import AdmiralSwiftUI

struct ContentView: View {
    @Binding private var scheme = TwoTitlePrimaryButtonScheme()
    
    var body: some View {
        TwoTitlePrimaryButton(
          leftText: "08.06.20 — 14.08.20", 
          rightText: "Select", 
          action: {},
          scheme: $scheme
        )
    }
}
```


