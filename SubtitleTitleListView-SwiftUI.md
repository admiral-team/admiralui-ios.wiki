## Class 

A view object with subtitle and title

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193790036-3ba88cb5-668b-4d65-abb0-f5431e88f50c.svg"/>

***

# Declaration

```
public struct SubtitleTitleListView: View, LeadingListViewComponent
```

# Overview

This component allows you to set the title and subtitle with line limit.

## Configure a `SubtitleTitleListView` with limited lines:
```
SubtitleTitleListView(
            title: "Nam libero tempore, cum soluta nobis est eligendi optio cumque nihil impedit quo minus id quod maxime placeat facere possimus, omnis voluptas assumenda est, omnis dolor repellendus. Temporibus autem quibusdam et aut officiis debitis aut rerum necessitatibus saepe eveniet ut et voluptates repudiandae sint et molestiae non recusandae. Itaque earum rerum hic tenetur a sapiente delectus, ut aut reiciendis voluptatibus maiores alias consequatur aut perferendis doloribus asperiores repellat",
            subtitle: "subtitle",
            lineLimit: 2
)
```

## Configure a `SubtitleTitleListView` with unlimited lines:
```
SubtitleTitleListView(
            title: "Nam libero tempore, cum soluta nobis est eligendi optio cumque nihil impedit quo minus id quod maxime placeat facere possimus, omnis voluptas assumenda est, omnis dolor repellendus. Temporibus autem quibusdam et aut officiis debitis aut rerum necessitatibus saepe eveniet ut et voluptates repudiandae sint et molestiae non recusandae. Itaque earum rerum hic tenetur a sapiente delectus, ut aut reiciendis voluptatibus maiores alias consequatur aut perferendis doloribus asperiores repellat",
            subtitle: "subtitle"
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).