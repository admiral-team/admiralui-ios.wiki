## Overview
`CodeInputControl` - A control of the entered user characters. Used for secure password entry.

## Code
```
CodeInputControl(
                text: .constant("1234"),
                itemsCount: 5,
                status: .normal)
```

You can create a `CodeInputControl` by specifying the following parameters in the initializer

```
Initializer parameters:
 - text - Binding<String> Observable property for control count input text
 - itemsCount - value of Int. The property is responsible for the possible number of input characters
 - status - this parameter is responsible for the display style CodeInputControl. Can be in three states: normal, success, error. Default state is a normal.
```

## Live Example
To run live demo with `CodeInputControl` open Xcode and run project with Example target. Then in the main page -> RadioButton:

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
