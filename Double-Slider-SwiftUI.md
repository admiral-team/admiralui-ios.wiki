## Struct 

A view that display two movable sashes that slide in for maximum control over ventilation

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/194554063-41bff33c-611a-4211-9003-6e3fec9c92a3.svg"/> 

***

# Declaration

```
public struct DoubleSliderView: View
```

# Overview

Component present a view with lower and upper thumb image with line of progress. You can also control the maximum and minimum values of DoubleSlider.

# Live example

<img width = "400" height = "50" src="https://user-images.githubusercontent.com/100690555/195093403-31e796d0-279c-42ef-803d-73ea9493ea50.gif"/> 

# Configure a `DoubleSlider`

```
DoubleSliderView(
    valueFrom: .constant(1),
    valueTo: .constant(100),
    minValue: 1,
    maxValue: 100,
    segmentSize: .constant(.zero),
    gestureChange: {}
)
```

# Tracking slider value changes

```
@State private var sliderValueFrom = 0
@State private var sliderValueTo = 50

DoubleSliderView(
    valueFrom: $sliderValueFrom,
    valueTo: $sliderValueTo,
)
.onChange(of: sliderValueFrom) { value in ...}
.onChange(of: sliderValueTo) { value in ... }
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).