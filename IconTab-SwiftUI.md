## Class 

A horizontal control that consists of multiple segments, each segment functioning as a  image with text. 

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190435123-22a40519-1936-486d-86ac-d1b6bfe0627a.svg"/>

***

# Declaration

```
public struct IconTab: View
```

# Overview

The component is used to switch between two or three tabs. It is presented in two versions without additional indentation.

# Configure a `IconTab`

```
 @State private var selectedTab: Int = 0
 IconTab(
     models: [
         IconTabModel(
             image: Image(uiImage: Asset.IconTabs.mobile.image),
             text: "One"
         ),
         IconTabModel(
             image: Image(uiImage: Asset.IconTabs.card.image),
             text: "Two"
         )
     ],
     selection: $selectedTab
 )
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).