## Struct 

A view that displays the input text view with send button and file handle button.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193514853-8a0741a3-d8ca-4dc0-baad-a503c690c1e1.svg"/>

***

# Declaration

```
public struct ChatInput: View, AccessabilitySupportUIKit
```

# Overview

The component for typing a text message and sending message.

# Live example 

<img width = "420" height = "700" src="https://user-images.githubusercontent.com/100690555/195082580-d1072a3e-55a3-4c92-8c4a-1d43953f61cc.gif"/>

# Configure a Chat Input

Configure a chat input with default parameters:

```
 ChatInput(
     .constant("Text"),
     placeholder: "Введите сообщение",
     tapSendButton: {},
     tapFileButton: {},
     isShowFileButton: true
)
```

***

Control an autocapitalizationType and autocorrectionType

```
ChatInput(
  autocapitalizationType: .none,
  autocorrectionType: .default,
)
```

***

Set maximum number of lines and max height of chat input

```
ChatInput(
  maxHeight: 300,
  maxNumberOfLines: 10,
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).