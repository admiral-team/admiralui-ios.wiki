## Class 

A horizontal control that consists of multiple segments, each segment functioning as a discrete button with image.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193930932-ba9f2ac4-6739-4cdd-8362-9edce123d2bd.svg"/>

***

# Declaration

```
public class LogoTab: PlainSegmentedControl, AnyAppThemable
```

# Overview

A segmented control is a linear set of two or more segments, each of which functions as a button with image. Use a segmented control to provide closely related choices that affect an object, state, or view. For example, a segmented control can help people switch between views in a toolbar. Avoid using a segmented control to enable actions, such as adding, removing, or editing content.

# Configure a Logo tab
Configuration a Logo tab the similar UISegmentedControl, but for useful we added constructor with images.

```
let segmentControl = LogoTab(images: [UIImage(), UIImage()])
segmentControl.selectedSegmentIndex = 0
```

# Live example

<img width = "420" height = "700" src="https://user-images.githubusercontent.com/100690555/194069835-d7c25428-c7aa-4876-b205-bca9d9e9b08b.gif"/>

# Handle a selection 

You register the target-action methods for a segmented control using the _valueChanged_.

```
segmentControl.addTarget(self, action: #selector(segmentedValueChanged), for: .valueChanged)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
