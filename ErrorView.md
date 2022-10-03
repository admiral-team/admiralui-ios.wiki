## Class 

A view contains text label and link control.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193419311-f28048d2-126c-449f-8fbb-2ae54402f2fb.svg"/>

***

# Declaration

```
public final class ErrorView: UIView, AnyAppThemable
```

# Overview

Error view serves for presenting important information about error.

# Configure a Error view
For configuration to error view need set text for text label and text for link button.

```
let errorView = ErrorView()
errorView.text = "Text"
errorView.buttonTitle = "Button text"
```

# Handle a tap link
For handling tap to link button need set delegate.

```
let errorView = ErrorView()
errorView.delegate = self
```

Method _didTapButton_ for recognising tap link button in protocol _ErrorViewDelegate_.

```
func didTapButton(_ errorView: ErrorView)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
