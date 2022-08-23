* [ProgressView](https://github.com/admiral-team/admiralui-ios/wiki/AdmiralUIKit-Views-Chat-ProgressView-ProgressView)
* [CircularTrackView](https://github.com/admiral-team/admiralui-ios/wiki/AdmiralUIKit-Views-Chat-ProgressView-CircularTrackView)






## Overview
`ProgressView` - the component that presents backgound image with loader for uploading and downloading tasks.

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
To run live demo with `ProgressView` open Xcode and run project with Example target. Then in the Chat -> ProgressView

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).