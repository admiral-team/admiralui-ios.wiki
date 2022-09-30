## Class 

A view contains action views. It serves presenting action views with title and image when user swipe view.

**Default type ActionBarView**

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193251741-cde5738d-cf10-46b0-a680-be4a94dd7df0.svg"/>

**Second type ActionBarView**

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193251956-3da7bef3-5d2f-4b1d-86b8-7fcfe196ae65.svg"/>

***

# Declaration

```
class ActionBarView: UIView, ActionBarViewStyleProtocol, AnyAppThemable 
```

# Overview

Swipe action can be displayed when an row on a table view swiped. The action can be displayed right and can be displayed with a custom tint color and a system image.

# Configure a Action Bar View
For configuration Action Bar you must create ActionItemBarAction for presenting in Action bar. After you can configure Action bar.

```
let action = ActionItemBarAction(
              image: UIImage(),
              imageStyle: .primary,
              style: .default,
              text: "Text",
              handler: {}
            )

let actionBarView = ActionBarView(style: .default)
actionBarView.appendAction(action)
actionBarView.frame.size = CGSize(width: 240, height: 80)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
