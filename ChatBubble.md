## Class 

A view for chat message.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193514721-84935201-70a3-486f-9748-a16c92e05f95.svg"/>

***

# Declaration

```
public final class ChatBubbleView: UIView, AnyAppThemable
```

# Overview

The component displays sent and received text messages, it is presented in two versions: Outgoing (outgoing in interactive color) and Incoming (incoming in default color). It is possible to select the status of the message, you should pay attention to the sequence of messages, the last message needs to include the last message setting.

For a text message, you should set the maximum width to 260px by yourself by line wrapping. Also, for short messages in text message layers, it is possible to change the position of the status and time of departure.

You can change the chat bubble status image by setting following state:
- loading
- error
- sent
- receive
- read
- none

# Configure a `ChatBubbleView`

```
let message = ChatBubbleView()
message.chatStatus = .sent
message.chatDirection = .left
message.messageText = "Hello"
message.timeTitle = "22:33"
message.name = "Example message"
message.state = .default
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).