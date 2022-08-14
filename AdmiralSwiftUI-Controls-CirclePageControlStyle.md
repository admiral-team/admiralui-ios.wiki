## Overview
`CirclePageControlStyle` - the style for creating the Button.
To configure the current button style for a view hierarchy, use the buttonStyle(_:) modifier.
You can create buttons in two styles: (default, additional) by specifying style in init CirclePageControlStyle:.

## Code
```
Button(action: {}, label: {})
     .buttonStyle(CirclePageControlStyle(totalPages: 7, style: .additional))
```
You can create a button with CirclePageControlStyle specifying the following parameters in init:

```
Initializer parameters:
 - step: Binding<Int> - The current page of page control.
 - style: CirclePageSliderStyle - The style of button.
 - totalPages: Int - The number of pages of page control.
```

There is two types of style:
Additional - the style with additional colors in elements including cirle, progress indicator and arrow icon;
Default - the style with accent colors in elements including cirle, progress indicator and arrow icon:

## Live Example
To run live demo with `CirclePageControlStyle` open Xcode and run project with Example target. Then in the main page open Page Controls/Circular:

<img src = "https://user-images.githubusercontent.com/100690555/184541005-052a8c24-b175-4720-a3ed-07646bd5a29e.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184541012-3db98957-0f3f-44bb-864c-87920582347c.png" width="400" height="650"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).

