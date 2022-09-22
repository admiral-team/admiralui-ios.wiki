## Class 

A transparent control with text that executes your custom code in response to user interactions.

<img width = "200" height = "150" src="https://user-images.githubusercontent.com/8963238/191618435-4dcd753e-2027-40e6-9963-7b1960ca7d09.svg"/>

***

# Declaration

```
open class GhostButton: CustomButton, AnyAppThemable, AccessibilitySupport
```

# Overview

Ghost Button is transparent button with text. It is used in cases where the main button is not enough, often paired with it when you need to designate several actions, one of which is the main one.

# Configure a Ghost Button
Configuration a Ghost button the similar UIButton.

```
let button = GhostButton()
button.setTitle("Text", for: .normal)
button.setImage(UIImage(), for: .normal)
button.setImage(UIImage(), for: .highlighted)
```

# Display loader in Button
Configure you button to view that shows that a task is in progress.

<img width = "200" height = "150" src="https://user-images.githubusercontent.com/8963238/191677270-ecb68a04-81d2-4e92-8c58-707aaae737d5.svg"/>

```
let button = GhostButton()
button.isLoading = true
```


## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
