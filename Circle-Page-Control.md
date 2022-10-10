## Class 

Circle Page Control - An element with a button and a circular indicator that shows the number of pages and makes it possible to navigate to the next page.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190432019-33347b6d-96ea-45f2-9264-6d43716a43d0.svg"/>

***

# Declaration

```
public class CirclePageControl: UIView, AnyAppThemable
```

# Live example 

<img width = "400" height = "650" src="https://user-images.githubusercontent.com/100690555/194084755-75d3fe48-6403-4eea-a3cb-8b856a93f066.gif"/>

# Overview

Circle PageControl may be needed to navigate to the next page of the view, for example by Onbording. Depending on the number of travelers, the circular indicator will be filled with color.

# Configure a `CirclePageControl`
Configuration a Circle PageControl with duration animation filling circular indicator

```
let pageControl = CirclePageControl()
pageControl.duration = 0.3
pageControl.currentPage = 0
pageControl.totalPages = 5
```

# CirclePageControlDelegate
For handling tap to center button and track change number of page, you need set delegate.
```
pageControl.delegate = self
```
The delegate must adopt the  protocol `CirclePageControlDelegate`.
CirclePageControlDelegate implements two methods:
```
func didTapCenterButton()
func didChangePage(page: Int)
```
## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).