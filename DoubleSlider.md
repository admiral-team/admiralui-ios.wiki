## Class 

A control for selecting a single value from a continuous range of values

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/194554063-41bff33c-611a-4211-9003-6e3fec9c92a3.svg"/> 

***

# Declaration

```
public final class DoubleSlider: UIControl, AnyAppThemable
```

# Overview

Component present a view with lower and upper thumb image with line of progress. You can also control the maximum and minimum values of DoubleSlider.

# Live example

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/8963238/195091459-a685dec9-4647-447b-849c-cc9867a30a0d.gif"/>

# Configure a `DoubleSlider`

```
let slider = DoubleSlider()
```

# Tracking slider value changes

```
let slider = DoubleSlider()
slider.addTarget(self, action: #selector(sliderDidChange(_:)), for: .valueChanged)

@objc private func sliderDidChange(_ slider: Slider) {
    print(slider.lowerValue, slider.upperValue)
}
```

# Update min and max value of slider

```
slider.minimumValue = value
slider.maximumValue = value
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).