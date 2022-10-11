## Class 

A horizontal control with scroll that consists of multiple segments, each segment functioning as a discrete text button. It contains line bottom of selected segment. 

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193999620-59e0bb98-5831-4b2c-b8f6-b2da3024b8b7.svg"/>

***

# Declaration

```
public class UnderlineSegmentedControl: BaseUnderlineSegmentedControl, AnyAppThemable
```

# Overview

A scrollable horizontal segmented control is a linear set of two or more segments, each of which functions as a button. Use a segmented control to provide closely related choices that affect an object, state, or view. For example, a segmented control can help people switch between views in a toolbar. Avoid using a segmented control to enable actions, such as adding, removing, or editing content. Also you can set that segmented control will not scrollable and can expand over its entire width.

# Live example

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/8963238/195102499-a93cf97a-d60c-4b20-b9c8-8a26ff0da5e8.gif"/>
<img width = "400" height = "700" src="https://user-images.githubusercontent.com/100690555/194034091-829f843b-8586-45d1-8d81-9703a595415d.gif"/>

# Configure a Underline Segmented Control
Configuration a Underline Segmented Control the similar UISegmentedControl, but for useful we added constructor with titles.

```
let segmentControl = UnderlineSegmentedControl(items: ["One", "Two"])
segmentControl.selectedSegmentIndex = 0
```

If you want to set the indent from the edge, you may use property _contentInset_.

```
segmentControl.contentInset = UIEdgeInsets(
    top: 0.0,
    left: 16.0,
    bottom: 0.0,
    right: 16.0)
```

You can set that segmented control will not scrollable and can expand over its entire width.

```
segmentControl.isStaticTabs = true
```

# Handle a selection 

You register the target-action methods for a segmented control using the _valueChanged_.

```
segmentControl.addTarget(self, action: #selector(segmentedValueChanged), for: .valueChanged)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
