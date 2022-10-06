## Class 

An object that displays an editable text area in your interface. It serves for enter sms code.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194308205-7cfd1a91-5ea3-4aa6-a119-0f55ab5306e3.svg"/>

***

# Declaration

```
open class TextField: TextFieldInput, AnyAppThemable, AccessibilitySupport
```

# Overview

Text fields allow users to type text into an app. They are used to build forms, send messages, create search experiences, and more. In this recipe, explore how to create and style text fields. Text field contains input text, placeholder, input text, helper text or error message, right view.

# Configure a Text Field
Configuration a text field the similar UITextField. This example show how set text for input text, text for placeholder and text for helper text label.

```
let textField = TextField()
textField.text = "Text"
textField.placeholder = "Placeholder"
textField.info = "Info"
```

Text field may be in three state.

### Default

The normal state of the field in which the user can edit textfield

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194308205-7cfd1a91-5ea3-4aa6-a119-0f55ab5306e3.svg"/>

```
textField.state = .normal
```

### Error

The error state is useful to show the user an error.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194308102-7a615598-b388-4247-add2-8bb03a8666e1.svg"/>

```
textField.state = .error
```

### Disabled

The disabled state disable user input and hide input text.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194308353-00c35b11-8942-4d27-af30-4be108adbeb3.svg"/>

```
textField.state = .disabled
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
