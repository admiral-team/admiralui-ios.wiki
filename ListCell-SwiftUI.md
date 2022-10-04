## Class 

A view that displays leading, trailing and image views

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193783754-f4f8fd40-6bd4-4ffc-806f-e963fd4868d1.svg"/>

***

# Declaration

```
public struct ListCell<L, C, T>: ListViewCell where L: View , C: View, T: View
```

# Overview

`ListCell` allows you to dynamically build cells by leading, center and trailing rules. 


## Live example

<img width = "420" height = "450" src="https://user-images.githubusercontent.com/100690555/193827718-d481ae24-134b-4075-88d5-63fecf74f8d8.png"/>


## Configure a `ListCell` with center element:
```
 ListCell<EmptyView, SubtitleTitleListView, EmptyView>(
     centerView: {
         SubtitleTitleListView(
             title: "Title",
             subtitle: "Subtitle"
         )
     }
 )
```

## Configure a `ListCell` with center and trailing elements:
```
ListCell(
  centerView: { TitleListView(title: item.title) },
  trailingView: { ArrowListView() }
)
```

You can also control highlighting by adding **isHighlighted** property:

```
ListCell(
  centerView: { TitleListView(title: item.title) },
  trailingView: { ArrowListView() },
  isHighlighted: .constant(true)
)
```

## Configure a `ListCell` with leading, center and trailing elements:
```
ListCell(
   leadingView: { ImageCardListView(cardImage: Image(uiImage: Asset.Card.rnb.image)) },
   centerView: { TitleListView(title: "Title") },
   trailingView: { IconListView(image: Image(uiImage: Asset.Card.rnb.image)) }
)
```

You can also mark cell as selected by adding **isSelected** property:

```
ListCell(
   leadingView: { ImageCardListView(cardImage: Image(uiImage: Asset.Card.rnb.image)) },
   centerView: { TitleListView(title: "Title") },
   trailingView: { IconListView(image: Image(uiImage: Asset.Card.rnb.image)) },
   isSelected: .constant(false)
)
```

## 

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).