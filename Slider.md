## Class 

A control for selecting a single value from a continuous range of values

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/194561156-654309dd-87f8-4e83-8b81-5dc33d45d282.svg"/>

***

# Declaration

```
public final class Slider: UIControl, AnyAppThemable
```

# Overview

Component present a view with thumb image and line of progress. You can also control current value of Slider.

# Live example

<img width = "400" height = "250" src="https://user-images.githubusercontent.com/8963238/195135274-c1301ebd-8108-45a8-ac7c-e093672a13af.gif"/>

# Configure a `Slider`

```
let slider = Slider()
```

# Tracking slider value changes

```
let slider = Slider()
slider.addTarget(self, action: #selector(sliderDidChange(_:)), for: .valueChanged)

@objc private func sliderDidChange(_ slider: Slider) {
    print(slider.value)
}
```

# Update min and max value of slider

```
slider.minimumValue = 0
slider.maximumValue = 1000
```

# Update current value of slider

```
slider.value = 500
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).