## Class 

An object that displays an editable text area in your interface. It serves for entering bank card.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190223123-b60d0f8a-59de-49c7-9d11-b3444c070b68.svg"/> 

***

# Declaration

```
public struct BankCardTextField<T>: TextFieldInput, AccessabilitySupportUIKit, Identifiable where T: View
```

# Overview

Text field serves for entering bank card number. Text field contains input text, placeholder, input text, helper text or error message, right view.

# Live example

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/8963238/195056200-ff26ed53-312f-4da4-9ac9-91eda1313e2b.gif"/>

# Configure a Text Field

```
BankCardTextField(
     value: .constant(""1111 2222 3333 4444""),
     placeholder: "1111 2222 3333 4444",
     info: .constant("Additional text")
)
```

Text field may be in three state.

### Default

The normal state of the field in which the user can edit textfield

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194311609-14bc7dd8-295c-49d4-9e2e-97e4ce44adc3.svg"/>

```
BankCardTextField(
 state: .normal
)
```

### Error

The error state is useful to show the user an error.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194311875-721da1af-adb3-47f5-9272-3195865a9d69.svg"/>

```
BankCardTextField(
 state: .error
)
```

### Disabled

The disabled state disable user input and hide input text.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194311994-9dc892d6-6f3b-42ab-aaf0-4f71bf39f5a7.svg"/>

```
BankCardTextField(
 state: .disabled
)
```

# Configure a `BankCardTextField` with text formatter

```
BankCardTextField(
     value: .constant("Text"),
     formatter: BlocFormatter(format: { value in
         return "text" + value
     }
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).