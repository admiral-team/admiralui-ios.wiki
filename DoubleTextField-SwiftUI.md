## Class 

An object that displays two editable text fields

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190215350-2fca3652-cc4f-4ed8-badf-c274ebc47229.svg" /> 

***

# Declaration

```
public struct DoubleTextField<T1, T2>: View where T1: TextFieldInput, T2: TextFieldInput
```

# Overview

Double input in one line, presented in two dimensions 50/50 and 70/30 as a percentage.

There are four available states:

- normal
- error
- disabled
- readOnly

# Live example

<img width = "500" height = "700" src="https://user-images.githubusercontent.com/100690555/194083026-25500164-d4b4-45a1-89b4-31f017c972a9.gif"/> 


# Configure a `DoubleTextField` with 50/50 dimension

```
@State private var state: TextInputState = .normal
DoubleTextField(
  firstTextField: StandardTextField($firstText, placeholder: "Placeholder", name: "Optional Label", state: $state),
  secondTextField: StandardTextField($secondText, placeholder: "Placeholder", name: "Optional Label", state: $state),
  alignment: .ratio(ration: 0.5),
  info: "Info",
  infoNumberOfLines: 1,
  state: $state
)
```

# Configure a `DoubleTextField` with 70/30 dimension 

```
@State private var state: TextInputState = .error
DoubleTextField(
     firstTextField: StandardTextField($text, placeholder: "P1", name: "Optional Label", state: .constant(.normal)),
     secondTextField: StandardTextField($textSecond, placeholder: "P2", name: "Optional Label", state: .constant(.normal)),
     alignment: .ratio(ration: 0.7),
     info: "Info",
     infoNumberOfLines: 1,
     state: .constant(.normal)
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).