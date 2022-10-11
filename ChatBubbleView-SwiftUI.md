## Struct 

A view for chat message with title time and status

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193514721-84935201-70a3-486f-9748-a16c92e05f95.svg"/>

***

# Declaration

```
public struct ChatBubbleView: View
```

# Overview

The component displays sent and received text messages.

# Configure a Chat Bubble view

```
ChatBubbleView(
  text: "Text message",
  time: "14:52",
  name: "Татьяна"
)
```
<img width = "200" height = "150" src="https://user-images.githubusercontent.com/100690555/195080885-7e79e47c-3d84-46df-979d-cc0d11bf4134.svg"/>

***

You can also set status of message by passing status property in the initializer:

```
ChatBubbleView(
  text: "Text message",
  time: "14:52",
  name: "Татьяна",
  status: .sent
)
```

<img width = "200" height = "150" src="https://user-images.githubusercontent.com/100690555/195080384-b0fdfc07-24b6-4a45-afc5-251e38e4fc64.svg"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).