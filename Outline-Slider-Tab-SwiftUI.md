## Struct 

An object with horizontal control and scroll that consists of multiple segments, each segment functioning as a discrete text button.

<img width = "400" height = "350" src="https://user-images.githubusercontent.com/100690555/190435347-da5f51f9-b24e-4600-bd01-ad75952faa90.svg"/>

***

# Declaration

```
public struct OutlineSliderTab: View 
```

# Overview

A horizontal scrollable segmented control is a linear set of two or more segments, each of which functions as a button. Use a segmented control to provide closely related choices that affect an object, state, or view. For example, a segmented control can help people switch between views in a toolbar. Avoid using a segmented control to enable actions, such as adding, removing, or editing content.

# Live example

<img width = "420" height = "700" src="https://user-images.githubusercontent.com/100690555/195105346-3fbd8a03-283b-4b9a-94fd-8bf0c8ddc97c.gif"/>

# Configure a Outline Slider Tab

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
