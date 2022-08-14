## Overview
`CheckBox` - A type of button that lets the user choose between two opposite states, actions, or values. A selected checkbox is considered on when it contains a checkmark and off when it's empty.

## Code
```
CheckBox(
        isSelected: .constant(true),
        text: "Your name of checkbox")
```

You can create a button with `CheckBox` specifying the following parameters in init:

```
Initializer parameters:
 - text - value of String. Your text will be shown to the right of checkbox
 - isSelected - Binding<Bool>. Observable property for displaying the selected checkbox
 - checkState - CheckControlState. This parameter is responsible for the display style checkbox. Can be in two states: normal, error. Default state is a normal.
```

## Live Example
To run live demo with `CheckBox` open Xcode and run project with Example target. Then in the main page open Page/CheckBox:

<img src = "https://user-images.githubusercontent.com/100690555/184543283-183bd8c9-9fac-429f-be60-b7c4cc79b95f.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184543288-0063e914-1862-40c4-b05a-3b37edcebccb.png" width="400" height="650"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
