## Class 

A view object for present action bar.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193784431-96557892-f301-487a-9272-6b5d9c4023a4.svg"/>

***

# Declaration

```
public struct ActionCellView<T>: View where T: ListViewCell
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
 ActionCellView(cellView: ListCell(centerView: {
     TitleMoreDetailTextMessageListView(
         title: "Title",
         more: "More",
         detaile: "Summ",
         detaileMore: "More",
         subtitle: "Subtitle",
         tagText: "Percent",
         messageText: "Text message")
 }, trailingView: {
     ArrowListView()
 }), actions: [
     ActionItemBarAction(
         image: Image("Your image"),
         handler: {}),
     ActionItemBarAction(
         image: Image("Your image"),
         handler: {}),
     ActionItemBarAction(
         image: Image("Your image"),
         handler: {})]
 )
```

## Configure a `ActionCellView` secondary
```
 ActionCellView(cellView: ListCell(centerView: {
     TitleMoreDetailTextMessageListView(
         title: "Title",
         more: "More",
         detaile: "Summ",
         detaileMore: "More",
         subtitle: "Subtitle",
         tagText: "Percent",
         messageText: "Text message")
 }, trailingView: {
     ArrowListView()
 }), actions: [
     ActionItemBarAction(
         image: Image("Your image"),
         handler: {}),
     ActionItemBarAction(
         image: Image("Your image"),
         handler: {}),
     ActionItemBarAction(
         image: Image("Your image"),
         handler: {})],
  style: .secondary
 )
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).