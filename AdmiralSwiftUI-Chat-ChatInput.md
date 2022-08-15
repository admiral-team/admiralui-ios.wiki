## Overview
`ChatInput` - A view for chat input message and add files.

## Code
```
 ChatInput(
     .constant("Text"),
     contentType: .default,
     returnKeyType: .send,
     autocapitalizationType: .none,
     autocorrectionType: .default,
     isResponder: .constant(false),
     placeholder: "Введите сообщение",
     tapSendButton: {},
     tapFileButton: {},
     isShowFileButton: true
 )
```

You can create a `ChatInput` by specifying the following parameters in the initializer

```
 - content: Binding<String - The text that the text field displays.
 - contentType: UIKeyboardType - The semantic meaning for a text input area.
 - returnKeyType: UIReturnKeyType - The visible title of the Return key.
 - autocapitalizationType: UITextAutocapitalizationType - The autocapitalization style for the text object.
 - autocorrectionType: UITextAutocorrectionType - The autocorrection style for the text object.
 - isResponder: Binding<Bool?> - Is ChatInput responder
 - placeholder: String - The string that displays when there is no other text in the text field.
 - tapSendButton: @escaping () - Tap send button. Return true if you want clear text.
 - tapFileButton: @escaping () - Tap file button.
 - isShowFileButton: Bool - Will the file button be shown.
 - formatter: Formatter?
 - isSendButtonDisabled: Bool? - Flag send button disabled.
 - maxNumberOfLines: Int? - Max number of lines input.
 - maxHeight: CGFloat? - Max height input
 - onCursorPosition: An action to perform change cursor position. On enter 3 parameters - startCursor, currentCursor, text. Return cursor position.
```

## Live Example
To run live demo with `ChatInput` open Xcode and run project with Example target. Then in the Chat -> Input

<img src = "https://user-images.githubusercontent.com/100690555/184588307-36f73d38-d8bb-4c09-aba9-90deacc386ca.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184588317-edeb1a8d-857d-45a5-986a-e1c8268ad194.png" width="400" height="650"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
