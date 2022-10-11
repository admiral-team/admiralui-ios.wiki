## Class 

An object that displays an editable text area in your interface.  It serves for entering bank card.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194310664-9a804a10-68dd-4b14-a941-725b84263335.svg"/>

# Declaration

```
public class BankCardTextField: TextFieldInput, AnyAppThemable, AccessibilitySupport
```

# Overview

Text field serves for entering bank card number. Text field contains input text, placeholder, input text, helper text or error message, right view.

# Live example

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/8963238/195056200-ff26ed53-312f-4da4-9ac9-91eda1313e2b.gif"/>

# Configure a Text Field

Configuration a text field the similar UITextField. This example show how set text for input text, text for placeholder and text for helper text label.

```
let textField = BankCardTextField()
textField.text = "1111 2222 3333 4444"
textField.placeholder = "1111 2222 3333 4444"
textField.info = "Additional text"
```

Text field may be in three state.

### Default

The normal state of the field in which the user can edit textfield

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194311609-14bc7dd8-295c-49d4-9e2e-97e4ce44adc3.svg"/>

```
textField.state = .normal
```

### Error

The error state is useful to show the user an error.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194311875-721da1af-adb3-47f5-9272-3195865a9d69.svg"/>

```
textField.state = .error
```

### Disabled

The disabled state disable user input and hide input text.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194311994-9dc892d6-6f3b-42ab-aaf0-4f71bf39f5a7.svg"/>

```
textField.state = .disabled
```

## Configure right view

You have the option to set any view on right side text field. For example, you can set camera button with icon in right view for interaction with camera.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194311609-14bc7dd8-295c-49d4-9e2e-97e4ce44adc3.svg"/>

```
textField.trailingView = UIView()
```

## Handle changing text 

Handling text in text field the similar UITextField. Need set delegate

```
textField.delegate = self
```

After you can implementation methods from protocol _TextFieldInputDelegate_.

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).