## Class 
# PrimaryButton
A main control that executes your custom code in response to user important interactions. 
It is advisable to use one such button on the screen.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/191497614-b07831d3-2a24-4d5f-a3b5-3b9c142226c4.svg"/>

***

# Declaration

```
open class PrimaryButton: CustomButton, AnyAppThemable, AccessibilitySupport
```

# Overview

Primary Button is main type button. It serves for presentation important actions. This type of button is brightly then other buttons. It is advisable to use one such button on the screen.

# Configure a Primary Button
Configuration a Primary button the similar UIButton.

```
let button = PrimaryButton()
button.setTitle("Text", for: .normal)
button.setImage(UIImage(), for: .normal)
button.setImage(UIImage(), for: .highlighted)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
