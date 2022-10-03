## Class 

A view contains title label, description label and link button.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193598606-24fc6a56-ac33-4ef7-afc3-c771f41b4853.svg"/>

***

# Declaration

```
open class BigInformer: UIView, AnyAppThemable, AccessibilitySupport
```

# Overview

Informer is a component that used to show some information.

# Configure a Big Informer View
For configuration a big informer view need to set title text, description text and text for link button.

```
let informerView = BigInformerView()
informerView.titleText = "Title"
informerView.descriptionText = "Description"
informerView.linkText = "Link"
```

Also you can set style background for big informer. For example, if you want show information with error we recommend use style _error_.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193602796-b09448bc-82b7-44a4-94c4-37756c052c60.svg"/>

```
informerView.style = .error
```

# Handle a tap link
For handling tap to link button need set delegate.

```
informerView.delegate = self
```

Method _didTapLinkLabel_ for recognising tap link button in protocol _BigInformerDelegate_.

```
func didTapLinkLabel(_ bigInformer: BigInformer)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
