## Class 

A secondary control that executes your custom code in response to user additional interactions.

<img width = "200" height = "150" src="https://user-images.githubusercontent.com/8963238/191618320-f57534e0-efad-4e07-a2d4-08785d197f99.svg"/>

***

# Declaration

```
open class SecondaryButton: CustomButton, AnyAppThemable, AccessibilitySupport
```

# Overview

Secondary Button is additional type of button. It serves for presentation additional actions. The button has a border around it. It can be used as a stand-alone button or paired with a transparent button.

# Configure a Secondary Button
Configuration a Secondary button the similar UIButton.

```
let button = SecondaryButton()
button.setTitle("Text", for: .normal)
button.setImage(UIImage(), for: .normal)
button.setImage(UIImage(), for: .highlighted)
```

# Display loader in Button
Configure you button to view that shows that a task is in progress.

<img width = "200" height = "150" src="https://user-images.githubusercontent.com/8963238/191677942-14680e9d-2c4d-4237-a921-f671425a80a0.svg"/>

```
let button = SecondaryButton()
button.isLoading = true
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
