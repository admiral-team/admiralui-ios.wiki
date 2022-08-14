## Overview
`CustomSwitch` - A custom control that toggles between on and off states.
To configure the current toggle style for a view hierarchy, use the toggleStyle(_:) modifier.
You can create CustomSwitch in the Default, Active states..

## Code
```
@State private var isOn: Bool = true
CustomSwitch(isOn: $isCustomSwitchOn)
            .disabled(false)
CustomSwitch(isOn: $isCustomSwitchOn)
```

You can create a `CustomSwitch` by specifying the following parameters in the initializer

```
Initializer parameters:
 - isOn - Bool - Enabled/Disabled flag
```

## Live Example
To run live demo with `CustomSwitch` open Xcode and run project with Example target. Then in the main page -> Switcher:

<img src = "https://user-images.githubusercontent.com/100690555/184544926-6d54b335-8a76-4228-9685-4db2dfb9f78d.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184544928-7667f22b-c44d-4f0b-8c08-a9bdd1f0caac.png" width="400" height="650"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
