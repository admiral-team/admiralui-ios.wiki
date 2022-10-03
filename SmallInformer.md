## Class 

A view contains only text in bubble view with arrow.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193604770-13eeb341-84b3-4960-aa5c-8ba45dac4aba.svg"/>

***

# Declaration

```
open class SmallInformer: UIView, AnyAppThemable, AccessibilitySupport
```

# Overview

Informer is a component that used to show additional information.

# Configure a Small Informer View
For configuration a small informer view need to set only text.

```
let informerView = SmallInformer()
informerView.titleText = "Title"
```

Also you can set style background for small informer. For example, if you want show information with error we recommend use style _error_.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193605740-3137eed1-6acd-4aed-bbc8-81ae1ba6c531.svg"/>

```
informerView.style = .error
```

# Configure arrow in Small Informer View
For configuration corner for arrow need use method _setArrowDirection(direction: SmallInformerArrowDirection)_. 
Direction can be one of 4 types:
```
/// The arrow is at the top left
case up
/// The arrow is at the bottom left
case down
/// The arrow is at the top right
case upRight
/// The arrow is at the bottom right
case downRight
```

If you want to set arrow in bottom right corner:

```
informerView.setArrowDirection(direction: . downRight)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
