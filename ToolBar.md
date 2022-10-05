## Class 

A control that displays one or more buttons vertically or horizontally edge of your interface.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190436173-db43435f-53d5-4ed4-8ce4-fbb4165a0c72.svg"/>

***

# Declaration

```
open class Toolbar: UIView, AnyAppThemable
```

# Live example

<img width = "400" height = "150" src="https://user-images.githubusercontent.com/100690555/194033156-429581c6-3b1e-486b-bfe3-b5bfcad57fa4.gif"/>


# Overview

The control panel displays one to four control items at the bottom of the screen. Each control point is represented by an icon and a text label. Touching one of the control icons takes the user to the control center associated with that icon.

# Configure a `ToolBar`
Configure vertical ToolBar width four toolbar items and first selected item

```
    private let toolbar = Toolbar()
    private let item1 = ToolbarItem(title: "Оплатить", image: Asset.Toolbar.card.image)
    private let item2 = ToolbarItem(title: "Пополнить", image: Asset.Toolbar.getCash.image)
    private let item3 = ToolbarItem(title: "Подробнее", image: Asset.Toolbar.info.image)
    private let item4 = ToolbarItem(title: "Настройки", image: Asset.Toolbar.settings.image)

    toolbar.setItems(items: [item1, item2, item3, item4])
    toolbar.style = .vertical
    toolbar.selectedItem = 1
```

# ToolbarDelegate
For handling tap to toolbar's item and track number of selected item, you need set delegate.
```
toolbar.delegate = self
```
The delegate must adopt the  protocol `ToolbarDelegate`.
ToolbarDelegate implements one methods:
```
func didSelectItem(at index: Int)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).