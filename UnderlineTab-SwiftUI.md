## Class 

UnderlineTab - A horizontal control with scroll that consists of multiple segments, each segment functioning as a discrete text button. Has a line under view.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190435414-a01f6c58-c1da-4ee3-a11d-d0a0f185fb50.svg"/>

***

# Declaration

```
public struct UnderlineTab: View
```

# Live example

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/100690555/194034091-829f843b-8586-45d1-8d81-9703a595415d.gif"/>

# Overview

The component is used to switch between multiple tabs. UnderlineTab is presented in one version with already planned margins - 16px on the left, 22px on top and 14px on the bottom. You have the ability to enable and disable tabs, change the order of the selected tab.

# Configure a `SmallInformer `

```
@State private var selectedItem: Int = 0
UnderlineTab(
 items: ["One", "Two", "Three"],
 selection: $selectedItem,
 offset: .constant(16.0)
)

```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).