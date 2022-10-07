## Class 

A control for selecting range of values from one value.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/194519039-c29e31b2-ec7a-4c74-8489-798c77147807.svg"/>

***

# Declaration

```
public class InputRangeTextField: UIView, AnyAppThemable, AccessibilitySupport
```

# Overview

InputRangeTextField allows you to select a value from the indicated range by swiping or using manual input.

Any text value (rubles, dollars, days, years, etc.) can be added to the range. In this case, the value is substituted only in the input field. 

The Input Range element can be used independently of the input field. Change the position of the slider: In the layers, select Change kerning, then in the text options change the Letter Spacing (Kerning) parameter

# Live example

<img width = "420" height = "720" src="https://user-images.githubusercontent.com/100690555/194521277-8d0b1e9e-777f-40f2-921f-f3ecce458726.gif"/> 

# Configure a `InputRangeTextField`

```
let inputRangeTextField = InputRangeTextField()
inputRangeTextField.name = name
inputRangeTextField.info = info
inputRangeTextField.minimumValue = 10
inputRangeTextField.maximumValue = 1000
inputRangeTextField.leadingText = "₽"
inputRangeTextField.placeholder = "10"
inputRangeTextField.text = String(Int(inputRangeTextField.value))
inputRangeTextField.keyboardType = .numberPad
```

# InputRangeTextFieldDelegate

For handling change of InputRangeTextFieldDelegate, you need set delegate.
```
inputRangeTextField.delegate = self
```
The delegate must adopt the  protocol `InputRangeTextFieldDelegate`.
InputRangeTextFieldDelegate implements four methods:
```
@objc optional func inputRangeTextFieldSliderValue(_ slider: InputRangeTextField) -> Float
@objc optional func inputRangeTextFieldSliderValueDidChange(_ slider: InputRangeTextField) -> String?
@objc optional func inputRangeTextFieldSliderMinBorderDidChange(_ slider: InputRangeTextField) -> String?
@objc optional func inputRangeTextFieldSliderMaxBorderDidChange(_ slider: InputRangeTextField) -> String?
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).