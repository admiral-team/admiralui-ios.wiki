## Class 

A horizontal control made of multiple segments with center title and description.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190435210-a891be26-4750-461d-ae75-3a0f593a7f4a.svg"/>

***

# Declaration

```
public struct InformerTab: View
```

# Overview

The component is used to switch between two or three tabs.

# Live example

<img width = "400" height = "150" src="https://user-images.githubusercontent.com/8963238/195141061-6b9a5115-340e-4239-b9ef-34001d0ffe48.gif"/>

# Configure a Informer Tab

```
@State private var selectedItem: Int = 0
InformerTab(
    items: [
        InformerSegmentedItem(title: "2 900 ₽", subtitle: "в месяц"),
        InformerSegmentedItem(title: "2 900 ₽", subtitle: "в месяц")
    ],
    customView: AnyView("Your View"),
    selection: $selectedItem,
    offsetSegment: .constant(16.0)
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).