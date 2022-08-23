## Overview
`ErrorView` - the component is used to attract the user's attention as a message.

## Code
```
let errorView = ErrorView()
 errorView.text = "button"
 errrorView.action = {}
```

You can create a ErrorView with the zero frame rectangle by specifying the following parameters in init:
```
 - text: String - Information text
 - buttonTitle: String - Title for the button
 - isLoading: Bool - The loading flag of GhostButton. Activates when flag sets to true and dissapier when flag sets to false.
```

## Live Example
To run live demo with `ErrorView` open Xcode and run project with Example target. Then in the main page -> ErrorView -> ErrorView:

<img src = "https://user-images.githubusercontent.com/100690555/184583399-c0a3235b-eeba-4556-a1ea-0e91f20ff54b.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184583410-9c365775-275c-4190-804f-18f9df049b44.png" width="400" height="650"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).