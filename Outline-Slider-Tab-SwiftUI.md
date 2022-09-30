## Class 

OutlineSliderTab - A horizontal control with scroll that consists of multiple segments, each segment functioning as a discrete text button.

<img width = "400" height = "350" src="https://user-images.githubusercontent.com/100690555/190435347-da5f51f9-b24e-4600-bd01-ad75952faa90.svg"/>

***

# Declaration

```
public struct OutlineSliderTab: View 
```

# Overview

`OutlineSliderTab` - A horizontal control with scroll that consists of multiple segments, each segment functioning as a discrete text button. Has a border along the contour of the view. The component is used to switch between multiple tabs. OutlineSliderTab is presented in one version with already planned margins - 16 pixels on the left and 8 pixels on top and bottom. You have the ability to enable and disable tabs, change the order of selected tabs.

# Configure a `OutlineSliderTab`

```
 OutlineSliderTab(
    items: [OutlineSliderTabItem(title: "One", badgeStyle: .default), OutlineSliderTabItem(title: "Two", badgeStyle: nil)],
    selection: $isTwoItemControlsState,
    offset: .constant(16.0)
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
