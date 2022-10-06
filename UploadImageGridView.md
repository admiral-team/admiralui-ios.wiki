## Class 

A view that display container with UploadingImageView components

<img width = "300" height = "300" src="https://user-images.githubusercontent.com/100690555/194316933-de818a9f-c021-45d3-9394-8a065201289e.svg"/>

***

# Declaration

```
public final class UploadImageGridView: UIView, AnyAppThemable
```

# Overview

The component displays grid view with number of `UploadingImageView` components. This view can be located at the right edge and left edge. 

The construction of this component occurs by passing number of models which are called `UploadImageItem`. You can also set the time and status of this component by setting public propertiers.

# Live demo

<img width = "420" height = "700" src="https://user-images.githubusercontent.com/100690555/194350193-348ba25e-684b-451f-a5ad-eb051cd93523.gif"/>

# Configure a `UploadImageGridView`

```
let models = [
 UploadImageItem(
   image: Asset.Chat.photo.image,
   style: .default,
   state: .default
 ),
 UploadImageItem(
   image: Asset.Chat.photo.image,
   style: .default,
   state: .default
 )
]

let uploadImageGridView = UploadImageGridView()
uploadImageGridView.models = models
uploadDocumentView.direction = .left
uploadDocumentView.chatStatus = .receive
uploadDocumentView.chatTime = "12:53"
```

# Changing the state of items 

```
let models = [
 UploadImageItem(
   image: Asset.Chat.photo.image,
   style: .default,
   state: .loading
 ),
 UploadImageItem(
   image: Asset.Chat.photo.image,
   style: .default,
   state: .loading
 )
]

let uploadImageGridView = UploadImageGridView()
uploadImageGridView.models = models
uploadDocumentView.direction = .left
uploadDocumentView.chatStatus = .receive
uploadDocumentView.chatTime = "12:53"
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).