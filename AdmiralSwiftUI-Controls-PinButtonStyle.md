## Overview
`PinButtonStyle` - The style for creating the Pin Button. Pin Button - tеhe component displays the position of the object on the map, exists in two states: Default and Selected. It is also possible to change the company logo inside the component or install an icon.

## Code
```
 Button(action: {}, label: {})
        .buttonStyle(PinButtonStyle(
        image: "Your image",
        isSelected: .constant(false)))
```

You can create a PinButtonStyle by specifying the following parameters in the initializer:
```
Initializer parameters:
 - images - value of Image. The image is used to set the icon of the element
 - isSelected - Binding<Bool>. Observable property for displaying the selected checkbox
```

## Live Example
To run live demo with `PinButtonStyle` open Xcode and run project with Example target. Then in the main page open Page Controls/PinButtonStyle:

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).

