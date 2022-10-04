## Class 

A group of components is used for navigation and indicates the number of possible pages (steps), the library is present in two versions: CirclePageControl and ScrollablePageControl

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190432019-33347b6d-96ea-45f2-9264-6d43716a43d0.svg"/>

***

# Declaration

```
public class CirclePageControl: UIView, AnyAppThemable
```

# Overview

A horizontal page control logically corresponds to the Circle option, while there is an additional option to switch pages using a swipe of the whole page. Additionally, when using this option, it is necessary to provide for the use of the “Next” button.

# Configure a `CirclePageControl`

```
let pageControl = CirclePageControl()
pageControl.duration = 0.3
pageControl.currentPage = 0
```

# CirclePageControlDelegate
For handling tap to center button and track change number of page, you need set delegate.
```
pageControl.delegate = self
```
The delegate must adopt the  protocol `CirclePageControlDelegate`.
CirclePageControlDelegate implements two methods:
```
func didTapCenterButton() {}
func didChangePage(page: Int) {}
```
## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).