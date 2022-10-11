## Class 

A horizontal control that consists of multiple segments, each segment functioning as a discrete button with text and subtext.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194044914-5a7d91d9-419b-4e17-8bc9-015428049a57.svg"/>

***

# Declaration

```
public class InformerTabSegmentedControl: TabSegmentedControl, SegmentControlContainerContent, AnyAppThemable
```

# Overview

A segmented control can display a title and subtitle. When you add and remove segments, you can request that the action be animated with sliding and fading effects.

# Live example

<img width = "400" height = "200" src="https://user-images.githubusercontent.com/8963238/195141061-6b9a5115-340e-4239-b9ef-34001d0ffe48.gif"/>

# Configure an Informer Tab Segmented Control
Configuration an informer tab segmented control the similar UISegmentedControl, but for useful we added constructor with title and subtitle.

```
let segmentControl = InformerTabSegmentedControl(items: [
    InformerTab(title: "2 900 %", subtitle: "in month"),
    InformerTab(title: "2 900 $", subtitle: "in month")]
)
segmentControl.selectedSegmentIndex = 0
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
