## Class 

The appearance and behavior of a toggle.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/100690555/190433421-027ef262-3bf6-4912-b021-fe48d48ba0c8.svg"/>

***

# Declaration

```
public class RadioControl: CheckControl
```

# Overview

Used to select between a number of mutually exclusive values. When one radio button in a group is selected, the other radio buttons in the group cease to be selected. 

# Live example

<img width = "420" height = "700" src="https://user-images.githubusercontent.com/100690555/194073203-0e498759-802e-49df-9380-2e045bbc0280.gif"/>

# Configure a RadioControl
Class RadioControl inherit UIControl. Configuration selected state of RadioControl set isSelected property.

```
let radioControl = RadioControl()
radioControl.isSelected = true
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
