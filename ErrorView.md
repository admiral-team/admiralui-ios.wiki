## Class 

A view text label and link control. It serves for presenting import information about error.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193419311-f28048d2-126c-449f-8fbb-2ae54402f2fb.svg"/>

***

# Declaration

```
public final class ErrorView: UIView, AnyAppThemable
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

# Display loader in Button
Configure you button to view that shows that a task is in progress.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/191684895-161ba30a-b027-420a-a0cf-55104affdf4b.svg"/>

```
let button = PrimaryButton()
button.isLoading = true
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
