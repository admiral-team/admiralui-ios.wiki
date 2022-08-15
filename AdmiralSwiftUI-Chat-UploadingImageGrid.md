## Overview
`UploadingImageGrid` - the component that used to add imageViews to group.

## Code
```
public var body: some View {
 let testModel = UploadImageModel(
 isLoading: .constant(true),
 time: "14:52",
 backgroundImage: nil
 )
 UploadingImageGrid(models: [testModel], direction: .left)
}
```

You can create a `UploadingImageGrid ` by specifying the following parameters in the initializer

```
- models: list of imageView models
- direction: direction message
```

## Live Example
To run live demo with `UploadingImageGrid` open Xcode and run project with Example target. Then in the Chat -> Uploading Photo

<img src = "https://user-images.githubusercontent.com/100690555/184586297-3a5c83ed-c7fe-41d4-9733-e86935ebc1e1.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184586300-210de77a-44b3-419b-87a6-3c1716702c38.png" width="400" height="650"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
