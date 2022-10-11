## Class 

Interface presentation view controller that will be presented using the PanModal transition. 

<img width = "450" height = "300" src="https://user-images.githubusercontent.com/8963238/194644711-144b1372-9139-47a9-9a5e-70b54f9bb484.svg"/>

***

# Declaration

```
public protocol BottomSheetPresentable: AnyObject
```

# Overview

Interface serves for presenting view controller by PanModal transition. This view of controller is bottom sheet view. Bottom sheets are surfaces containing supplementary content that are anchored to the bottom of the screen. For example, you can see work bottom sheet in Apple maps.

# Live example

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/8963238/195054493-20c3afe3-de7e-46ef-8c97-3892e60e34e0.gif"/>

# Configure a Bottom Sheet

For configuration PanModal transition in your controller need that your UIViewController comply with the protocol _BottomSheetPresentable_. After need implement property _panScrollable_, you need show our object which inhered UIViewScroll.

```
class BottomSheetExampleViewController: UIViewController, BottomSheetPresentable {
    
    var panScrollable: UIScrollView? {
        tableView
    }

}
```

# Adjusting Heights

Height values of the panModal can be adjusted by overriding _shortFormHeight_ or _longFormHeight_.

```
var shortFormHeight: PanModalHeight {
    return .contentHeight(300)
}

var longFormHeight: PanModalHeight {
    return .maxHeightWithTopInset(40)
}
```

# Updates at Runtime

Values are stored during presentation, so when adjusting at runtime you should call _panModalSetNeedsLayoutUpdate()_

```
func viewDidLoad() {
    hasLoaded = true

    panModalSetNeedsLayoutUpdate()
    panModalTransition(to: .shortForm)
}

var shortFormHeight: PanModalHeight {
    if hasLoaded {
        return .contentHeight(200)
    }
    return .maxHeight
}
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
