## Class 

The label that marks and catalogs information to facilitate the search process.

<img width = "200" height = "150" src="https://user-images.githubusercontent.com/100690555/190429115-5bad62fa-ed9c-4f54-a939-0c51b3159944.svg"/>

<img width = "260" height = "150" src="https://user-images.githubusercontent.com/100690555/190428601-3ad4fbc8-2241-4cb2-bd9d-144e6cf17615.svg"/>

***

# Declaration

```
open class TagControl<T: UIView, V: UIView>: UIControl, AnyAppThemable, AccessibilitySupport
```

# Live example 

<img width = "420" height = "700" src="https://user-images.githubusercontent.com/100690555/194041037-77c5cb24-3dac-4ca0-81c4-a655d2bba1e8.gif"/>

# Overview

**Tag** - a label that marks and catalogs information to facilitate the search process. 

They can be either active (clickable) or inactive. In the library, the component is presented in five types: Primary, Additional, Success, Attention and Error, in two states of each: default and disabled. Any of them can be used to display statuses and states, as needed.

Additionally, it is possible to change the composition of attributes through Variants. The width of the component depends on the content.

**Chips** -  the view that represents a list of selected filters, options, or any items from the list.

**Chips** and **Tag** can be created by `TagControl`.

# Configure a tag

```
let imageView = UIImageView(frame: CGRect(origin: .zero, size: 24))
imageView.image = image
let view = TagControl()
view.style = .success
view.setTitle("Title")
view.leadingView = imageView
```

# Configure a chip

```
let imageView = UIImageView(frame: CGRect(origin: .zero, size: 24))
imageView.image = image

let button = UIButton(frame: CGRect(origin: .zero, size: 24))
button.setImage(buttonImage, for: .normal)
let view = TagControl()
view.style = .error
view.setTitle("title")
view.leadingView = imageView
view.trailingView = button
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).