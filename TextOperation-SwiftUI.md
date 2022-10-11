## Struct 

A view with title, time description and status.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193514923-22cf6554-b152-403b-b11a-9090d13fc0c4.svg"/>

***

# Declaration

```
public struct TextOperationView: View
```

# Overview

The component displays sent and received messages showing operations on banking products. 

# Live example

<img width = "420" height = "750" src="https://user-images.githubusercontent.com/100690555/195084302-326b2d18-4846-461a-a665-4cde45b68f88.png"/>

# Configure a Text Operation View

Configure a text operation view with .success style 

```
TextOperationView(
 style: .success,
 chatStatus: .receive,
 direction: .left,
 time: "21:21",
 title: "+ 35 000 ₽",
 description: "НПО «Ромашка»"
)
```

*** 

Configure a text operation view with .error style 

```
TextOperationView(
 style: .error,
 chatStatus: .receive,
 direction: .left,
 time: "21:21",
 title: "+ 35 000 ₽",
 description: "НПО «Ромашка»"
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).