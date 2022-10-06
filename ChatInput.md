## Class 

A view for chat input message and add files

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193514853-8a0741a3-d8ca-4dc0-baad-a503c690c1e1.svg"/>

***

# Declaration

```
open class ChatInputView: TextViewInput, AnyAppThemable, AccessibilitySupport
```

# Overview

The component for typing a text message.

# Configure a `ChatInputView`

```
let chatInputView = ChatInputView()
chatInputView.actionState = .attachFiles
chatInputView.placeholder = Constants.chatPlaceHolder
```

# Detect changing the size of ChatInputView

```
let chatInputView = ChatInputView()
chatInputView.chatInputDelegate = self

extension InputChatViewController: ChatInputViewDelegate {
  func textViewSizeDidChange(_ chatInput: ChatInputView, size: CGSize) {
     ....
  }
}
```

# Handle the send button tap action

```
let chatInputView = ChatInputView()
chatInputView.chatInputDelegate = self

extension InputChatViewController: ChatInputViewDelegate {
  func didTapSendButton(_ chatInput: ChatInputView) {
     ...
  }
}
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).