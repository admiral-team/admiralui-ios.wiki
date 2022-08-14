## Overview
The style for creating the `SeveralPinButtonStyle `. Several Pin Button - the component displays the position of several objects on the map at one point, exists in three sizes: Small, Medium and Big - use the appropriate one depending on the number of characters.

## Code
```
static var body: some View {
Button(
        action: {},
        label: {Text("Button")})
        .buttonStyle(SeveralPinButtonStyle(value: .constant("34"))
)
```

You can create a SeveralPinButtonStyle by specifying the following parameters in the initializer:
```
Initializer parameters:
 - value - Binding<String>. Observable property for displaying text inside Pin Button
```

## Live Example
To run live demo with `SeveralPinButtonStyle ` open Xcode and run project with Example target. Then in the main page open Page Controls/SeveralPinButtonStyle:

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).

