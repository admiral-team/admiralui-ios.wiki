## Class 

A view object with title, more label, detaile label and message view.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193787884-128e7623-a1d5-4f58-ac84-d792ab4697d7.svg"/>

***

# Declaration

```
public struct TitleSubtitleButtonListView: View, LeadingListViewComponent
```

# Overview

The component belongs to the group of leading elements.

## Configure a `TitleSubtitleButtonListView` with limited lines:
```
TitleSubtitleButtonListView(
  title: "title",
  tagSubtitle: "tagSubtitle",
  tagText: "tagText",
  subtitle: "Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae dicta sunt explicabo",
  subtitleLineLimit: 3,
  buttonTitle: "button",
  buttonAction: nil
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).