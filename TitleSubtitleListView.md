## Class 

A view object that allows to create cell with title and subtitle.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193789715-90676aed-6c8d-4c30-a487-b332247fc29c.svg"/>

***

# Declaration

```
public struct TitleSubtitleListView: View, LeadingListViewComponent
```

# Overview

This component allows you to set the title and subtitle with line limit.

## Configure a `TitleSubtitleListView` with limited lines:
```
let titleSubtitleListView = TitleSubtitleListView()
titleSubtitleListView.title = "title"
titleSubtitleListView.subtitle = "At vero eos et accusamus et iusto odio dignissimos ducimus qui blanditiis praesentium voluptatum deleniti atque corrupti quos dolores et quas molestias excepturi sint occaecati cupiditate non provident, similique sunt in culpa qui officia deserunt mollitia animi, id est laborum et dolorum fuga. Et harum quidem rerum facilis est et expedita distinctio"
```

## Configure a `TitleLargeSubtitleListView` with unlimited lines:
```
let titleListView = TitleLargeSubtitleListView()
titleListView.title = "title"
titleListView.subtitle = "At vero eos et accusamus et iusto odio dignissimos ducimus qui blanditiis praesentium voluptatum deleniti atque corrupti quos dolores et quas molestias excepturi sint occaecati cupiditate non provident, similique sunt in culpa qui officia deserunt mollitia animi, id est laborum et dolorum fuga. Et harum quidem rerum facilis est et expedita distinctio"
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).