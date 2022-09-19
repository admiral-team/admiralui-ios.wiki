## Overview

**AdmiralTheme** - the framework that responsible for dynamic change app theming. At the same time, you can dynamically change not only colors, but also fonts.

**Advantages**:
- Support `Dark`, `Light`, `SMEDark`, `SMELight` themes
- More than 10+ custom colors and fonts for each theme
- Easy theme change setup
- Possibility of custom settings for changing the theme for each ui element
- Theme storage

## Live example:
<img width="742" alt="Снимок экрана 2022-09-08 в 18 26 06" src="https://user-images.githubusercontent.com/100690555/189162578-f63817de-b5b1-4376-abaf-91f5953546a0.png">

Lets create an example where we show how to set custom theme change setup:
- Create an @Environment(\.colorScheme) property to observe the app change theming and add onChange(:) method
- Add themeManager from `AdmiralTheme` and change theme when its needed
- Initialize scheme that has color and font settings and set it to view properties
```
struct ContentView: View {

    @Environment(\.colorScheme) var colorScheme
    @ObservedObject private var themeManager = Appearance.shared.swiftuiThemeManager

    var body: some View {
        let scheme = SwiftUIContentViewScheme(theme: themeManager.theme)

        ZStack {
            themeManager.theme.colors.backgroundAccentDark.swiftUIColor
            VStack {
                Text("Hello world")
                    .padding()
                    .background(scheme.contentViewColor.swiftUIColor)
                    .foregroundColor(scheme.textColor.swiftUIColor)
            }
        }
        .onChange(of: colorScheme) {
            themeManager.theme = $0 == .dark ? .dark : .light
        }
    }

}
```

## Initialize scheme:

```
struct SwiftUIContentViewScheme: AppThemeScheme {
    let backgroundColor: AColor
    let contentViewColor: AColor
    let textColor: AColor

    init(theme: AppTheme) {
        backgroundColor = theme.colors.backgroundAccentDark
        contentViewColor = theme.colors.backgroundAdditionalOne
        textColor = theme.colors.textPrimary
    }
}
```

**Here is an example of changing an app theme:**

<table>
  <tr>
     <td>
       <p>The dark theme</p>
       <img src = "https://user-images.githubusercontent.com/100690555/190967125-648c1b35-8a18-4cca-8781-3f1817b0ec73.png"/>
     </td>
     <td>
        <p>The light theme</p> 
        <img src = "https://user-images.githubusercontent.com/100690555/190967159-8ceaed10-9bb8-413e-b1eb-e9d767089477.png"/>
     </td>
  </tr>
</table>

## Classes, protocols overview:

All components in `AdmiralUI` have default scheme(_class_ or _struct_) that control visual parameters of view. <br>
Every scheme conform to `AppThemeScheme` _protocol_ that used in `ThemeProviders` which controls resetting a scheme when application calling a theme change. <br>

* `AppThemeScheme` - the public protocol that accepts `AppTheme` which gives an access to **ColorPalette** and **FontPalette**
* `AppTheme` - the public class that has **ColorPalette**, **FontPalette** and access to current app theme(**Light, Dark, SMELight, SMEDark**) 
* `AFont` - the public class that present a font with options like name, family, size, letterSpacing and textStyle. 
* `AColor` - the public struct that present a color with available information to use it in `AdmiralSwiftUI` or `AdmiralUIKit`




