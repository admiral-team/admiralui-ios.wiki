## Class 

A view object with check box view.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193809942-f5ca8b1f-c9e5-40cb-a40e-26c9c79a9e0a.svg"/>

***

# Declaration

```
open class CheckBoxListView: BaseListView, TralingListViewComponent, AnyAppThemable
```

# Overview

The cell with with check box view at the right edge.

## Configure a `CheckBoxListView`:
```
let checkBoxListView = CheckBoxListView()
checkBoxListView.text = "checkBoxListView"
checkBoxListView.isSelected = true
```

## Handle tap action:
```
let checkBoxListView = CheckBoxListView()
checkBoxListView.didSelect = {}
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).