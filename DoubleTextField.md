## Class 

A complex element which contains two text fields.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194412705-2c2544f6-f126-4478-a5d5-5eb21d891fe5.svg"/>

***

# Declaration

```
public class DoubleTextField<T1, T2>: UIView, AnyAppThemable, AccessibilitySupport where T1: TextField, T2: TextField
```

# Overview

Complex element contains two textfield which inheritance class TextField. Also you can set width relation between textfields.

# Live example

<img width = "500" height = "700" src="https://user-images.githubusercontent.com/100690555/194083026-25500164-d4b4-45a1-89b4-31f017c972a9.gif"/> 

# Configure a Double text field

For configuration text field need set two text field and property alignment, which means relation between them. Property alignment can be of three types. The first is set fixed width for first text field, the second type is set fixed width for second text field, The last is ratio between two text fields. If you set ratio 1, then width textfields will equal.

About configuration text field you can see <a href = "https://github.com/admiral-team/admiralui-ios/wiki/StandartTextField">here</a>.

```
let firstTextField = TextField()
firstTextField.name = "Optional label"
firstTextField.text = "Text"
firstTextField.placeholder = "Placeholder"
firstTextField.info = "Additional text"
        
let secondTextField = TextField()
secondTextField.name = "Optional label"
secondTextField.text = "Text"
secondTextField.placeholder = "Placeholder"
secondTextField.info = "Additional text"
        
let textField = DoubleTextField(
    firstTextField: firstTextField,
    secondTextField: secondTextField,
    alignment: .ratio(ration: 1))
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
