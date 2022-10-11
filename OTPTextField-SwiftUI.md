## Struct 

An object that displays an editable text area for enter sms code

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190220586-a722bad1-e871-4634-b4ce-0d81a3fd6a52.svg"/> 

***

# Declaration

```
public struct OTPTextField: TextFieldInput, AccessabilitySupportUIKit, Identifiable
```

# Overview

The login/password or SMS code entry field, a sufficient number of component states allows you to independently set the rules for entering data into the input.

There are for available states:
 - normal
 - error
 - disabled
 - readOnly

# Live example

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/195138976-705cef10-c10e-4df4-ab6e-31c4b9c463b2.gif"/>

# Configure a `OTPTextField `

Text field may be in three state.

### Default

The normal state of the field in which the user can edit textfield

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194308205-7cfd1a91-5ea3-4aa6-a119-0f55ab5306e3.svg"/>

```
OTPTextField(
    .constant("Text"),
    placeholder: "Placeholder",
    state: .constant(.noraml)
)
```

### Error

The error state is useful to show the user an error.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194308102-7a615598-b388-4247-add2-8bb03a8666e1.svg"/>

```
OTPTextField(
    .constant("Text"),
    placeholder: "Placeholder",
    state: .constant(.error)
)
```

### Disabled

The disabled state disable user input and hide input text.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194308353-00c35b11-8942-4d27-af30-4be108adbeb3.svg"/>

```
OTPTextField(
    .constant("Text"),
    placeholder: "Placeholder",
    state: .constant(.diabled)
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).