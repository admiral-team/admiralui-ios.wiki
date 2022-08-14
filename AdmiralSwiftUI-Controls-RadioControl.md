## Overview
`RadioControl` - A type of button that lets the user choose between two opposite states, actions, or values. They are applied when there is a list of options from which the user can select only one option.

## Code
```
RadioControl(
            isSelected: .constant(true),
            text: "Your name of RadioControl")
```

You can create a `RadioControl` by specifying the following parameters in the initializer

```
Initializer parameters:
 - text - value of String. Your text will be shown to the right of RadioControl
 - isSelected - Binding<Bool>. Observable property for displaying the selected RadioControl
 - checkState - this parameter is responsible for the display style RadioControl. Can be in two states: normal, error. Default state is a normal
```

## Live Example
To run live demo with `CirclePageControlStyle` open Xcode and run project with Example target. Then in the main page -> RadioButton:

<img src = "https://user-images.githubusercontent.com/100690555/184543603-1600101c-6bbe-4b37-8673-d8ca50aab8da.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184543586-a154b1e4-ecc3-4ac9-a61a-1ceebd64a30a.png" width="400" height="650"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
