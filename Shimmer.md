## Class 

An element that displays the loading of a row, an element, or an entire block

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190436572-52c78121-1057-4fc5-b9cd-37835910d2ec.svg"/>

***

# Declaration

```
final public class ShimmeringView: UIView, AnyAppThemable
```

# Overview

In the library, the component is presented in three versions, the desired size can be set independently. You can also control the animation cycle by setting public properties of `ShimmeringView`.

# Live example

<img width = "420" height = "720" src="https://user-images.githubusercontent.com/100690555/194552373-f2a636a7-e78b-4777-90a9-2f205c3c75ae.gif"/>

# Configure a ShimmeringView

```
let cardImageViewShimmerView = ShimmeringView()
cardImageViewShimmerView.start()
```

# Configure animation duration

```
let cardImageViewShimmerView = ShimmeringView()
cardImageViewShimmerView.shimmerTime = 2.0
```

# Stop animation 

```
let cardImageViewShimmerView = ShimmeringView()
cardImageViewShimmerView.finish()
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
