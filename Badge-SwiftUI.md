## Struct 

The component that shows a quantitative value, usually complements other components, for example, to show the number of alerts in the Bottom navigation or Toolbar section

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193579271-0c8fc071-f639-4525-987a-a49cc16681c0.svg"/>

***

# Declaration

```
public struct BadgeView<Content>: View where Content: View
```

# Overview

Badge is a component that usually complements other components and shows quantitative scores. For example, a tabs component can show the number of items in a bookmark. Or show the number of notifications in the notification panel.

# Configure a `BadgeView`

For configuration badge with style and image you need set value and image.
```
BadgeView(
   badgeStyle: .error,
   value: 1,
   content: {
       AssetSymbol.Category.Outline.acuringFuture.image
           .resizable()
           .aspectRatio(contentMode: .fit)
           .frame(width: 50.0, height: 50.0, alignment: .center)
   }
)
```

If you don't want show text of badge view. You can set text nil, then badge will present by point.

```
BadgeView(
   badgeStyle: .default,
   value: nil
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).