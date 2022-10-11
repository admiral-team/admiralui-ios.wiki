## Class 

An object that displays an editable text area

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190206550-30e50efa-1673-4066-96d8-b333483c309d.svg" /> 

***

# Declaration

```
public struct StandardTextField<T>: TextFieldInput, AccessabilitySupportUIKit, Identifiable where T: View
```

# Overview

An input field is a component for entering data in text form. It exists in various forms, depending on the purpose, one or another option is used. All components change their width depending on the device screen width. It does not have margins on the edges, but you can manually set the desired distance to 8 px / 16 px / 32 px through the Auto Layout settings.

Standard input field. Optional label can be more than one line.

# Live example

<img width = "400" height = "200" src="https://user-images.githubusercontent.com/8963238/195122476-f1653d19-547e-4b31-8377-cba6b0a6f781.gif"/>

# Configure a `StandardTextField`

```
StandardTextField(
     .constant("Text"),
     placeholder: "Placeholder",
     name: "Optional Label",
     state: .constant(.normal),
     info: .constant("Info")
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).