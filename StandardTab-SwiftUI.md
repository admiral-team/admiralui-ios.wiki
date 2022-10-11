## Class 

A horizontal control that consists of multiple segments, each segment functioning as a discrete button.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190433761-bf574960-ee0d-4030-aae3-9e06438035a7.svg"/>

***

# Declaration

```
public struct StandardTab: View
```

# Overview

A segmented control is a linear set of two or more segments, each of which functions as a button. Use a segmented control to provide closely related choices that affect an object, state, or view. For example, a segmented control can help people switch between views in a toolbar. Avoid using a segmented control to enable actions, such as adding, removing, or editing content. This control scaled to all with.

# Live example

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/8963238/195123914-b03ce852-d731-4b1c-91cb-81f8e7cf7d12.gif"/>

## Configure a `StandardTab`:
```
@State private var selectedItem: Int = 0
StandardTab(
  items: ["Default", "Disabled"],
  selection: $selectedItem
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).