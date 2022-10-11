## Class 

An object that displays an editable text area and slider.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190215775-70b2327e-94bf-4de1-a955-486561e9e8a8.svg"/> 

***

# Declaration

```
public struct InputRangeTextField<T>: TextFieldInput, AccessabilitySupportUIKit, Identifiable where T: View
```

# Overview

An input field with a slider allows you to select a value from the indicated range by swiping or using manual input.
Any text value (rubles, dollars, days, years, etc.) can be added to the range. In this case, the value is substituted only in the input field. The Input Range element can be used independently of the input field. Change the position of the slider: In the layers, select Change kerning, then in the text options change the Letter Spacing (Kerning) parameter

# Live example

<img width = "420" height = "720" src="https://user-images.githubusercontent.com/100690555/194521277-8d0b1e9e-777f-40f2-921f-f3ecce458726.gif"/> 

# Configure a `InputRangeTextField`

```
InputRangeTextField(
     .constant("Text"),
     placeholder: "Placeholder",
     name: "Optional label",
     state: .constant(.normal),
     info: .constant("Additional text"),
     sliderValue: 100,
     minValue: 100,
     maxValue: 1000
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).