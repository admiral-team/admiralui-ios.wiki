## Class 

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

# Configure a `OTPTextField `

```
 OTPTextField(
    .constant("Text"),
    placeholder: "Placeholder",
    state: .constant(.normal)
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).