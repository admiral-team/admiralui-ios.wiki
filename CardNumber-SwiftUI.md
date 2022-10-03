## Class 

An object that displays an editable text area for enter sms code

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190223123-b60d0f8a-59de-49c7-9d11-b3444c070b68.svg"/> 

***

# Declaration

```
public struct BankCardTextField<T>: TextFieldInput, AccessabilitySupportUIKit, Identifiable where T: View
```

# Overview

An input field is a component for entering data in text form. It exists in various forms, depending on the purpose, one or another option is used. All components change their width depending on the device screen width. It does not have margins on the edges, but you can manually set the desired distance to 8 px / 16 px / 32 px through the Auto Layout settings. Component states are switched through the right Variants panel.

The field for entering/scanning the card number.

# Configure a `BankCardTextField`

```
BankCardTextField(
     value: .constant("Text"),
     state: .normal,
     contentType: .numberPad,
     placeholder: "1111 2222 3333 4444",
     info: .constant("Info")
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