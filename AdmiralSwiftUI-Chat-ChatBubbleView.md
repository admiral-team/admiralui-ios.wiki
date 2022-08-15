## Overview
`ChatBubbleView` - A view for chat message.

## Code
```
 ChatBubbleView(
        text: "Hi, Andrey",
        direction: .left,
        time: "12:34",
        status: .error,
        name: "Антон")
```

You can create a `ChatBubbleView` by specifying the following parameters in the initializer

```
 - text: String - Text message.
 - direction: ChatDirection - A direction for text mesage. Can be: left, right
 - time: String - Time text message.
 - status: ChatStatus - A status ChatBubbleView. Can be in the following states: loading, error, sent, receive, read
 - name: String - Name text on up message.
 - isRoundAllCorners: Bool - Flag for round all corners.
```

## Live Example
To run live demo with `ChatBubbleView` open Xcode and run project with Example target. Then in the Chat -> Text Message

<img src = "https://user-images.githubusercontent.com/100690555/184587927-7cd246f5-cba5-41e4-ac69-8601d761ca26.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184587932-3fde127c-430c-4391-885f-1c2533aed52e.png" width="400" height="650"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
