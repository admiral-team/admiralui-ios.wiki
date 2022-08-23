## Overview
`UploadImageView` - the component that presents backgound image with loader for uploading and downloading tasks.

## Code
```
let uploadImageView = UploadImageView()
 uploadDocumentView.state = .loading
 uploadDocumentView.trackProgressStyle = .default
```

You can create a UploadImageView with the zero frame rectangle by specifying the following parameters in init:
```
- state: UploadDocumentState - The current state of UploadDocumentView.
- isAnimating: Bool - The flag that controls animation of trackView.
- progressCircleStyle: ProgressViewStyle? - The style of ProgressView.
- trackProgressStyle: ProgressViewStyle - The style of CircularProgressView.
```

## Live Example
To run live demo with `UploadImageView` open Xcode and run project with Example target. Then in the Chat -> Uploading Photo

<img src = "https://user-images.githubusercontent.com/100690555/184586297-3a5c83ed-c7fe-41d4-9733-e86935ebc1e1.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184586300-210de77a-44b3-419b-87a6-3c1716702c38.png" width="400" height="650"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).

![Simulator Screen Shot - iPhone 8 - 2022-08-23 at 15 14 51](https://user-images.githubusercontent.com/101252323/186155594-f9fcc691-cfa3-4f95-998e-0a2776579d0b.png)
![Simulator Screen Shot - iPhone 8 - 2022-08-23 at 15 14 57](https://user-images.githubusercontent.com/101252323/186155607-9e6ce0e7-6c86-419b-a110-d2a709d93643.png)
