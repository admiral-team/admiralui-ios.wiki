## Overview
`UploadDocumentView` - the component that presents a view with loader for uploading and downloading tasks.

## Code
```
 let uploadDocumentView = UploadDocumentView()
 uploadDocumentView.state = .loading
 uploadDocumentView.fileName = "File.pdf"
 uploadDocumentView.fileSize = "282 MB"
 uploadDocumentView.trackProgressStyle = .default
 uploadDocumentView.direction = .left
 uploadDocumentView.chatTime = "12:53"
```

You can create a UploadDocumentView with the zero frame rectangle by specifying the following parameters in init:

```
 - state: UploadDocumentState - The current state of UploadDocumentView.
 - direction: ChatDirection - The direction of chatBubbleStatusView.
 - fileName: String? - The text of file name label.
 - fileSize: String? - The text of file file size label.
 - chatStatus: ChatStatus? - The status of chatBubbleStatusView.
 - trackProgressStyle: ProgressViewStyle - Loading circle style.
 - isAnimating: Bool - The flag that controls animation of trackView.
 - chatTime: String? - The time of chatBubbleStatusView.
 - progressCircleStyle: ProgressViewStyle? - The style of ProgressView.
 - trackProgressStyle: ProgressViewStyle - The style of CircularProgressView.
```

## Live Example
To run live demo with `UploadDocumentView` open Xcode and run project with Example target. Then in the Chat -> Uploading File

<img src = "https://user-images.githubusercontent.com/100690555/184587164-7bf9078b-9276-4f86-8d04-704d897dd289.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184587182-5ac90614-1c60-45d5-97f2-6bb0e3249e84.png" width="400" height="650"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
