## Class 

A view object for present action bar.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193784431-96557892-f301-487a-9272-6b5d9c4023a4.svg"/>

***

# Declaration

```
public class ActionCellView<T>: UIView, AnyAppThemable, UIGestureRecognizerDelegate where T: ListViewCell
```

# Overview

The container to display ActionBar and ListCell. 

By default ActionBar is hidden. It is appears by swiping view to the left edge and disappear when swipe to the right edge.

There is two available styles for ActionCellView:
- default
- secondary 

## Live example

<img width = "400" height = "680" src="https://user-images.githubusercontent.com/100690555/193872159-4115efca-329f-432c-a510-42da577350dd.gif"/>


## Configure a `ActionCellView` default
```
/// Create an actions
let actions = [ActionItemBarAction(
    image: Asset.ActionBar.arrowUpOutline.image,
    imageStyle: .primary,
    style: .default,
    handler: {}
),
ActionItemBarAction(
    image: Asset.ActionBar.moreOutline.image,
    imageStyle: .accent,
    style: .default,
    handler: {}
)]

/// Create the ListCell 
let titleListView = TitleLargeSubtitleListView()
titleListView.title = "title"
titleListView.subtitle = "subtitle"
let cardListView = ImageCardListView()
cardListView.cardImage = UIImage()

let swipeView = SubtitleWithImageListView()
swipeView.subtitle = "subtitle"
swipeView.image = UIImage()

let listCell = ListCell(
   leadingView: cardListView,
   centerView: titleListView,
   tralingView: swipeView
)

/// Create an ActionCellView
let actionCellView = ActionCellView(cellView: listCell, style: .default)
```

## Configure a `ActionCellView` secondary
```
/// Create an actions
let actions = [ActionItemBarAction(
    image: Asset.ActionBar.arrowUpOutline.image,
    imageStyle: .primary,
    style: .secondary,
    handler: {}
),
ActionItemBarAction(
    image: Asset.ActionBar.moreOutline.image,
    imageStyle: .accent,
    style: .secondary,
    handler: {}
)]

/// Create the ListCell 
let titleListView = TitleLargeSubtitleListView()
titleListView.title = "title"
titleListView.subtitle = "subtitle"
let cardListView = ImageCardListView()
cardListView.cardImage = UIImage()

let swipeView = SubtitleWithImageListView()
swipeView.subtitle = "subtitle"
swipeView.image = UIImage()

let listCell = ListCell(
   leadingView: cardListView,
   centerView: titleListView,
   tralingView: swipeView
)

/// Create an ActionCellView
let actionCellView = ActionCellView(cellView: listCell, style: .default)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).