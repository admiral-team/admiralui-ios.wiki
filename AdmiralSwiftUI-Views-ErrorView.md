## Overview
`ErrorView` - the component is used to attract the user's attention as a message.

## Code
```
public var body: some View {
    ErrorView(
            text: "Text",
            buttonTitle: "Title",
            isLoadingButton: .constant(false)),
            buttonAction: {})
 }
```

You can create a `ErrorView ` by specifying the following parameters in the initializer

```
- text: String - Information text
- button Title: String - Title for the button
- isLoadingButton: Binding<Bool> - For button with an activity indicator
- button Action: @escaping () -> () - Closure for processing button tap
```

## Live Example
To run live demo with `ErrorView` open Xcode and run project with Example target. Then in the main page -> ErrorView -> ErrorView:

<img src = "https://user-images.githubusercontent.com/100690555/184583399-c0a3235b-eeba-4556-a1ea-0e91f20ff54b.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184583410-9c365775-275c-4190-804f-18f9df049b44.png" width="400" height="650"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
