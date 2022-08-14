## Overview

AdmiralUI support different styles for buttons:
* `PlatformButtonStyle`
* `PrimaryButtonStyle`
* `SecondaryButtonStyle`
* `GhostButtonStyle`
* `TwoTitlePrimaryButton`
* `TwoTitleGhostButton`

## Examples

### `PlatformButtonStyle` - The style for creating the Primary Button.
To configure the current button style for a view hierarchy, use the buttonStyle(_:) modifier.
You can create buttons in three sizes: (small, medium, big) by specifying size Type in init PrimaryButtonStyle:

## Code
```
Button("Text", action: {})
    .buttonStyle(PrimaryButtonStyle(isLoading: .constant(true)))
```
You can create a button with PlatformButtonStyle specifying the following parameters in init:

```
Big - the main button, the width of which depends on the width of the screen;
Medium - an additional button of a smaller size, the button does not change its size depending on the width of the screen;
Small - changes its width depending on the content inside it, often used with the keyboard.
You can create a button with an activity indicator instead of text by specifying isLoading: .constant(true) in init PrimaryButtonStyle. 
In this case, the text that you pass to the Button will not be shown, but the activity indicator will be shown instead: You can add accessibilityIdentifier (a string that identifies the element) in PrimaryButtonStyle
```

<hr>

### `PrimaryButtonStyle` -  The style for creating the Primary Button.
To configure the current button style for a view hierarchy, use the buttonStyle(_:) modifier.
You can create buttons in three sizes: (small, medium, big) by specifying size Type in init PrimaryButtonStyle:

## Code
```
Button("Text", action: {})
    .buttonStyle(PrimaryButtonStyle(isLoading: .constant(true)))
```
You can create a button with PlatformButtonStyle specifying the following parameters in init:

```
Big - the main button, the width of which depends on the width of the screen;
Medium - an additional button of a smaller size, the button does not change its size depending on the width of the screen;
Small - changes its width depending on the content inside it, often used with the keyboard.
You can create a button with an activity indicator instead of text by specifying isLoading: .constant(true) in init PrimaryButtonStyle. In this case, the text that you pass to the Button will not be shown, but the activity indicator will be shown instead: 
You can add accessibilityIdentifier (a string that identifies the element) in PrimaryButtonStyle
```

<hr>

### `SecondaryButtonStyle` - The style for creating the Secondary Button. A secondary button, for additional actions, is used independently or in combination with other types of buttons.
To configure the current button style for a view hierarchy, use the buttonStyle(_:) modifier.
You can create buttons in three sizes: (small, medium, big) by specifying size Type in init SecondaryButtonStyle::

## Code
```
Button("Text", action: {})
    .buttonStyle(SecondaryButtonStyle(sizeType: .small))
```
You can create a button with SecondaryButtonStyle specifying the following parameters in init:

```
Big - the main button, the width of which depends on the width of the screen;
Medium - an additional button of a smaller size, the button does not change its size depending on the width of the screen;
Small - changes its width depending on the content inside it, often used with the keyboard. 
You can create a button with an activity indicator instead of text by specifying isLoading: .constant(true) in init SecondaryButtonStyle. In this case, the text that you pass to the Button will not be shown, but the activity indicator will be shown instead:
```

<hr>

### `GhostButtonStyle` - The style for creating the Ghost Button. Is used in cases when the main button is not enough, often goes with it in pairs when you need to designate several actions, one of which is the main one.

 To configure the current button style for a view hierarchy, use the buttonStyle(_:) modifier.
 You can create buttons in three sizes: (small, medium, big) by specifying size Type in init GhostButtonStyle:

## Code
```
Button("Text", action: {})
    .buttonStyle(GhostButtonStyle(sizeType: .small))
```
You can create a button with GhostButtonStyle specifying the following parameters in init:

```
Big - the main button, the width of which depends on the width of the screen;
Medium - an additional button of a smaller size, the button does not change its size depending on the width of the screen;
Small - changes its width depending on the content inside it, often used with the keyboard.
 
You can create a button with an activity indicator instead of text by specifying isLoading: .constant(true) in init GhostButtonStyle. In this case, the text that you pass to the Button will not be shown, but the activity indicator will be shown instead:
```

<hr>

### `TwoTitleGhostButton` -  A TwoTitleGhostButton with two text headers (left and right). TwoTitleGhostButton - is used in cases when the main button is not enough, often goes with it in pairs when you need to designate several actions, one of which is the main one..

## Code
```
TwoTitleGhostButton(
                    leftText: "left Text",
                    rightText: "right Text",
                    leftAction: {},
                    rightAction: {})
```
You can create a button with TwoTitleGhostButton specifying the following parameters in init:

```
 - leftText - value of String
 - rightText - value of String
 - leftAction - the callback action by tapping left action the button
 - rightAction - the callback action by tapping right action the button
```

## Live Example
To run live demo with `Buttons` open Xcode and run project with Example target. Then in the main page -> Buttons:

<img src = "https://user-images.githubusercontent.com/100690555/184544663-4957b079-5424-4e59-b7b9-9f00c539158a.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184544664-6e85b619-d6a6-4c60-a922-96820b7dadfc.png" width="400" height="650"/>
</br>

<img src = "https://user-images.githubusercontent.com/100690555/184544681-a4e26993-cd78-423d-8759-bf0006c553cb.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184544689-0eacecb9-e1b4-405d-8562-48ce3d136c18.png" width="400" height="650"/>


## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).

