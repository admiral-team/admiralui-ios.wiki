## Class 

Complex user interface element which contains checkbox, title label and transparent button with text.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/191738194-816b831b-d2b9-4cce-853e-e8f346d4bb77.svg"/>

***

# Declaration

```
public class InfoAgreementView: UIView, AnyAppThemable
```

# Overview

Info Agreement View is complex ui element. It serves for presentation rule agree.

# Configure a Info Agreement View
Configuration checkbox text and text button.

```
let infoAgreementView = InfoAgreementView()
infoAgreementView.checkboxText = "I agree"
infoAgreementView.checkboxButtonText = "Open documents"
```

# Handle checkbox selection
To access to change of checkbox set delegate.

```
let infoAgreementView = InfoAgreementView()
infoAgreementView.delegate = self
```

Interface changing checkbox:
```
public protocol InfoAgreementViewDelegate: AnyObject {
    func checkBoxShouldSelected(_ checkBox: CheckBox) -> Bool
}
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).

