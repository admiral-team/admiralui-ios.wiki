## Overview
`TextOperationView` - the component that presents a rounded view with title, description and chatBubbleStatusView.

## Code
```
let textOperationView = TextOperationView()
     textOperationView.style = .success
     textOperationView.chatStatus = .receive
     textOperationView.direction = .left
     textOperationView.timeName = "21:21"
     textOperationView.titleName = "+ 35 000 ₽"
     textOperationView.discriptionName =  "НПО «Ромашка»"
```

You can create a TextOperationView with the zero frame rectangle by specifying the following parameters in init:
```
Initializer parameters:
style: TextOperationViewStyle - The style of TextOperationView.

 chatStatus: ChatStatus? - The status of ChatBubbleStatusView.

 direction: ChatDirection - The direction of ChatBubbleStatusView.

 time: String - A time of TextOperationView.

 title: String - A title text of TextOperationView.

 description: String - A description text of TextOperationView.
```

## Live Example
To run live demo with `TextOperationView ` open Xcode and run project with Example target. Then in the Chat -> TextOperationView 
![1](https://user-images.githubusercontent.com/101252323/186154360-7538c595-5247-498b-b109-c308755206b4.jpg)
![2](https://user-images.githubusercontent.com/101252323/186154368-0ccb47f0-e548-4a8d-b9e2-19bfd50d87a0.jpg)

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).