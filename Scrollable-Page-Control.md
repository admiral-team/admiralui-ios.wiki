## Class 

An element displays a row of indicator ellipses, each of which represents a page in a flat list.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190432225-7f327158-dc94-4d03-9875-d5bb14f0a4c1.svg"/>

***

# Declaration

```
public class ScrollablePageControl: UIView, AppThemeable
```

# Live example

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/100690555/194099757-2133b9d5-eed9-44da-ad7e-99d1bc31762d.gif"/>

# Overview

The scrolling row of indicators helps people navigate the list to find the page they want. Page controls can handle an arbitrary number of pages, making them particularly useful in situations where people can create custom lists.
Page controls appear as a series of indicator ellipse by default, representing the available pages. A solid ellipse denotes the current page. Visually, these ellipses are always equidistant, and are clipped if too many appear onscreen.

# Configure a `ScrollablePageControl`
Configuration a ScrollablePageControl with five indicators and first current page.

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