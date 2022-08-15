## Overview
`ZeroScreenView`- the component is used to attract the user's attention as a message. A view with title, subtitle and image.

## Code
```
 public var body: some View {
     ZeroScreenView(
         image: Image("Landscape_4"),
         title: "Title",
         subtitle: "Subtitle",
         buttonTitle: "Ok",
         buttonAction: {})
    }
 }
```

You can create a `ZeroScreenView ` by specifying the following parameters in the initializer

```
 - image: Image - The image displayed in the image view.
 - title: String - The text that the title label displays.
 - subtitle: String - The text that the subtitle label displays.
 - buttonTitle: String - The text that the button displays.
 - isLoadingButton: Binding<Bool> - For button with an activity indicator
```

## Live Example
To run live demo with `ZeroScreenView ` open Xcode and run project with Example target. Then in the Main Page -> Alerts -> ZeroScreenView 

<img src = "https://user-images.githubusercontent.com/100690555/184592672-abcbd609-d23d-467b-ac7b-cdbed7b8e5d3.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184592681-66fdd7f2-e27a-43c9-bd94-f8acbeee1bd3.png" width="400" height="650"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
