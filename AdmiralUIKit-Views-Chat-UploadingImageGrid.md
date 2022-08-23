## Overview
`UploadingImageGrid` - the component that presents a container view with some models.

## Code
```
 let uploadImageGridView = UploadImageGridView()
 uploadDocumentView.direction = .left
 uploadDocumentView.chatStatus = .receive
 uploadDocumentView.chatTime = "12:53"
```

You can create a UploadImageGridView with the zero frame rectangle by specifying the following parameters in init:

```
 - direction: ChatDirection - The direction of chatBubbleStatusView.
 - chatStatus: ChatStatus? - The status of chatBubbleStatusView.
 - chatTime: String? - The time of chatBubbleStatusView.
 - state: UploadImageGridState - The state of UploadImageGridView.
 - models: [UploadImageModel] - The initial models.
```

## Live Example
To run live demo with `UploadingImageGrid` open Xcode and run project with Example target. Then in the Chat -> Uploading Photo

<img src = "https://user-images.githubusercontent.com/100690555/184586297-3a5c83ed-c7fe-41d4-9733-e86935ebc1e1.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184586300-210de77a-44b3-419b-87a6-3c1716702c38.png" width="400" height="650"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).