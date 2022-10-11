## Struct 

A view that display container with photos

<img width = "300" height = "300" src="https://user-images.githubusercontent.com/100690555/194316933-de818a9f-c021-45d3-9394-8a065201289e.svg"/>

***

# Declaration

```
public struct UploadingImageGrid: View
```

# Overview

The component displays grid view with number of photos. 

# Live demo

<img width = "420" height = "700" src="https://user-images.githubusercontent.com/100690555/194350193-348ba25e-684b-451f-a5ad-eb051cd93523.gif"/>

# Configure a Uploading Image Grid

To create uploading image grid configure an array with UploadImageModel

```
let item = UploadImageModel(
  isLoading: .constant(true),
  time: "14:52",
  backgroundImage: nil
)
UploadingImageGrid(models: [item], direction: .left)
```

***

Changing the state of items 

```
let item = UploadImageModel(
  isLoading: .constant(false),
  time: "14:52",
  backgroundImage: nil
)
UploadingImageGrid(models: [item], direction: .left)
```

***

Changing the location of view, it can be left or right

```
UploadingImageGrid(models: [item], direction: .left)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).