## Class 

A header with header title, arrow and button.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193600273-d8e29e9d-4ae4-4c1c-b989-34094f710da2.svg"/>

***

# Declaration

```
public class ArrowWithButtonHeader: UIView, AnyAppThemable, AccessibilitySupport
```

# Overview

A view that display header, title and button. You can change the style of text by setting `headerStyle`.

# Configure a `ArrowWithButtonHeader`

```
let header = ArrowWithButtonHeader(title: "Title", buttonTitle: "Button", dropDownHeaderType: .down, headerStyle: .body)
```

# Handle the tap action on button by adding `ArrowWithButtonHeaderDelegate`:

```
extension UIViewController: ArrowWithButtonHeaderDelegate {
   
  func tapArrowWithButtonHeaderButton(_ button: UIButton) {
    ... 
  }

}
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).