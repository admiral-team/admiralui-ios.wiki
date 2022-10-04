## Class 

A group of components is used for navigation and indicates the number of possible pages (steps), the library is present in two versions: CirclePageControl and ScrollablePageControl

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190432225-7f327158-dc94-4d03-9875-d5bb14f0a4c1.svg"/>

***

# Declaration

```
public class ScrollablePageControl: UIView, AppThemeable
```

# Overview

Scrollable Page Control - A horizontal page control logically corresponds to the Circle option, while there is an additional option to switch pages using a swipe of the whole page. Additionally, when using this option, it is necessary to provide for the use of the “Next” button.

# Configure a `ScrollablePageControl`

```
let pageControl = ScrollablePageControl()
pageControl.numberOfPages = 5
pageControl.setCurrentPage(at: 0)
```
For change current page with animation in ScrollablePageControl, you can use public function `setCurrentPage`

```
pageControl.setCurrentPage(at: 1, animated: true)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).