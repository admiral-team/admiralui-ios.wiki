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

<img src = "https://user-images.githubusercontent.com/100690555/184585237-883788a3-16b6-48e7-95c8-89caa0a46867.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184585246-0d906386-9697-4f0e-a09d-a0f01d7777d7.png" width="400" height="650"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).