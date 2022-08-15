## Overview
`ToastView` - An input field with an informer. It is necessary if additional information may be required to fill in the field correctly.

## Code
```
ToastView(
     title: "At break point",
     linkText: "Link Text",
     linkAction: {},
     imageType: .info,
     imageColorType: .info,
     closeAction: {},
     type: .default
)
```

You can create a `ToastView` by specifying the following parameters in the initializer

```
 - title: Title of the toast.
 - linkText: Title of link button.
 - linkAction: Callback of the link button. If callback equal nil link button is hidden.
 - image: Image of the toast. If image equal nil image is hidden.
 - imageType: Type image.
 - imageColorType: Type color image.
 - closeAction: Callback of the close button. If callback equal nil close button is hidden.
 - imageAction: Callback of the top left image button.
 - closeView: A view for close action
 - type: Type color background toast.
```

## Live Example
To run live demo with `ToastView` open Xcode and run project with Example target. Then in the Main -> Alerts -> ToastView

<img src = "https://user-images.githubusercontent.com/100690555/184589301-994f83fd-dddc-42b7-a021-303f2130b3ac.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184589313-7a26a542-e5b8-488f-9999-aa366ab30bce.png" width="400" height="650"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
