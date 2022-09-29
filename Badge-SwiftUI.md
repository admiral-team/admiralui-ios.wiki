## Class 

The component that shows a quantitative value, usually complements other components, for example, to show the number of alerts in the Bottom navigation or Toolbar section

<img width = "400" height = "200" src="https://user-images.githubusercontent.com/100690555/190431651-f083457c-0b6b-4bf6-94c9-82a29139b8a2.svg"/>

***

# Declaration

```
public struct BadgeView<Content>: View where Content: View
```

# Overview

The Badge component shows a quantitative value, usually in addition to other components, for example, show the number of alerts in the Bottom navigation or Toolbar

In the library, the component is presented in two sizes: S and M, in five types: Primary, Additional, Success, Attention and Error, as well as in two states of each: Default and Disabled, any of them can be used to display statuses and states, if necessary. In a single size - 16x16 px.

# Configure a `BadgeView ` with number 

```
BadgeView(
   badgeStyle: .default,
   value: 1,
   content: {
       AssetSymbol.Category.Outline.acuringFuture.image
           .resizable()
           .aspectRatio(contentMode: .fit)
           .frame(width: 50.0, height: 50.0, alignment: /*@START_MENU_TOKEN@*/.center/*@END_MENU_TOKEN@*/)
   }
)
```

# Configure a `BadgeView ` without number 

```
BadgeView(
   badgeStyle: .default,
   value: nil,
   content: {
       AssetSymbol.Category.Outline.acuringFuture.image
           .resizable()
           .aspectRatio(contentMode: .fit)
           .frame(width: 50.0, height: 50.0, alignment: /*@START_MENU_TOKEN@*/.center/*@END_MENU_TOKEN@*/)
   }
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).