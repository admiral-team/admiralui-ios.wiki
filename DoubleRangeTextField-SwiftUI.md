## Class 

An object that displays an editable text area and slider.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190218873-70092b87-a1f8-427c-b9ed-5109ce5653f9.svg"/> 

***

# Declaration

```
public struct DoubleInputRangeTextField: AccessabilitySupportUIKit, Identifiable
```

# Overview

DoubleRangeTextField allows you to select a value from the indicated range by swiping or using manual input.

Any text value (rubles, dollars, days, years, etc.) can be added to the range. In this case, the value is substituted only in the input field. 

The Input Range element can be used independently of the input field. Change the position of the slider: In the layers, select Change kerning, then in the text options change the Letter Spacing (Kerning) parameter

# Live example

<img width = "420" height = "720" src="https://user-images.githubusercontent.com/100690555/194043215-bc7c78af-badd-4c3e-bf00-14c3d429caa6.gif"/> 

# Configure a `DoubleInputRangeTextField`

```
 @State private var state: TextInputState = .normal

 DoubleInputRangeTextField(
   .constant("Binding simple text"),
   contentTo: .constant("Binding content"),
   placeholderFrom: "PlaceholderFrom",
   placeholderTo: "PlaceholderTo",
   name: "Optional label",
   state: $state,
   info: .constant("Additional text"),
   sliderValueFrom: 100,
   sliderValueTo: 300,
   minValue: 100,
   maxValue: 1000,
   leadingText: .constant("₽"),
   trailingText: .constant("₽")
 )
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).