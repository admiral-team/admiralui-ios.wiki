## Struct 

A control that displays one or more buttons vertically or horizontally edge of your interface.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190436173-db43435f-53d5-4ed4-8ce4-fbb4165a0c72.svg"/>

***

# Declaration

```
public struct ToolBar: View 
```

# Live example

<img width = "400" height = "150" src="https://user-images.githubusercontent.com/100690555/194033156-429581c6-3b1e-486b-bfe3-b5bfcad57fa4.gif"/>


# Overview

The control panel displays one to four control items at the bottom of the screen. Each control point is represented by an icon and a text label. Touching one of the control icons takes the user to the control center associated with that icon.

# Configure a `ToolBar`

```
@State private var toolbarType: ToolBarType = .vertical
@State private var selectedIndex: Int
@State var items = [ToolBarItem]()
ToolBar(
   items: $items,
   type: $toolbarType,
   selectedIndex: $selectedIndex,
   onTap: {}
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).