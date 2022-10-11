## Struct 

Visual elements that convey a specific action or intention in response to user interactions.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/192235436-5bde7fd0-b6be-471e-afa8-b77afd26c423.svg"/>

***

# Declaration

```
public struct PrimaryLinkControlStyle: ButtonStyle
```

# Overview

The button style that presents button with image and text. Component сan be used to show hyperlinks in user interface.

# Configure a Primary Link Control

```
Button(action: {}, label: {})
        .buttonStyle(PrimaryLinkControlStyle(
            image: Image(uiImage: Asset.System.Outline.arrowRightOutline.image),
            text: "Link",
            direction: .left,
            style: .medium
     )
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
