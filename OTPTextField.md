## Class 

An object that displays an editable text area in your interface. It serves for enter sms code.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194260465-c890af0e-faa0-409d-b792-0f23eeb09920.svg"/>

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

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194291896-fd4e8316-1f29-4977-a5e5-8b03ce39bcba.svg"/>

```
textField.state = .normal
```

### Error

The error state is useful to show the user an error.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194293014-8c9151a4-f5ca-4765-baef-55212fa514a3.svg"/>

```
textField.state = .error
```

### Disabled

The disabled state disable user input and hide input text.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194293242-61ef667b-788e-4732-9ae3-3b0f7857949f.svg"/>

```
textField.state = .disabled
```


Text field may be in four state.

### Default

The normal state of the field in which the user can edit textfield

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194291896-fd4e8316-1f29-4977-a5e5-8b03ce39bcba.svg"/>

```
textField.state = .normal
```

### Read Only

The read only state disable user to modify textfield.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194292660-e7051652-2e33-4177-b15d-48001500547e.svg"/>

```
textField.state = .readOnly
```

### Error

The error state is useful to show the user an error.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194293014-8c9151a4-f5ca-4765-baef-55212fa514a3.svg"/>

```
textField.state = .error
```

### Disabled

The disabled state disable user input and hide input text.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194293242-61ef667b-788e-4732-9ae3-3b0f7857949f.svg"/>

```
textField.state = .disabled
```

## Configure right view

You have the option to set any view on right side text field. For example, you can set info button with icon in right view for describe text field.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194291896-fd4e8316-1f29-4977-a5e5-8b03ce39bcba.svg"/>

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
