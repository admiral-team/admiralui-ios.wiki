## Class 

An object that displays an alert message.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193419266-6063d9a4-ff1f-446d-a20e-a1f381fb6bb0.svg"/>

***

# Declaration

```
public class AlertViewController: UIViewController, AnyAppThemable
```

# Overview

Use this class to configure alerts and action buttons with the message that you want to display and the actions from which to choose.

# Configure a Alert View Controller
Configuration alert view controller is similar UIAlertController.

```
let vc = AlertViewController()
vc.title = "Header"
vc.message = "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua."
vc.image = UIImage()

vc.modalPresentationStyle = .custom
vc.modalTransitionStyle = .crossDissolve
```

For presentation alert view controller use method present from UIViewController.

```
present(vc, animated: true, completion: nil)
```

# Configure actions buttons

In addition to displaying a message to a user, you can associate actions with your alert controller to give people a way to respond. For each action you add using the _addAction_ method, the alert controller configures a button with the action details. When a person taps that action, the alert controller executes the block you provided when creating the action object.

```
let action = AlertAction(title: "Good", style: .primary) { [weak self] _ in
    self?.vc.dismiss(animated: true, completion: nil)
}
let secondAction = AlertAction(title: "Cancel", style: .alternative) { [weak self] _ in
    self?.vc.dismiss(animated: true, completion: nil)
}
vc.addAction(action)
vc.addAction(secondAction)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
