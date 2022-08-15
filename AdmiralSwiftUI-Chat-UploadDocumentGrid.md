## Overview
`UploadDocumentGrid` - the component that presents a view container for UploadDocumentView.

## Code
```
 public var body: some View {
     let testModelThree = UploadDocument(
         style: .accent,
         progressStyle: .accent,
         state: .download,
         fileName: "At breakpoint boundaries, mini units divide.pdf",
         fileSize: "65,6 МБ",
         time: "14:52"
     )

     let testModelThree = UploadDocument(
         style: .accent,
         progressStyle: .accent,
         state: .download,
         fileName: "At breakpoint boundaries, mini units divide.pdf",
         fileSize: "65,6 МБ",
         time: "14:52"
     )

    UploadDocumentGrid(documentsList: [testModel, testModelThree], direction: .right)
 }
```

You can create a `UploadDocumentGrid` by specifying the following parameters in the initializer

```
 - documentsList: [UploadDocument] - an array with UploadDocument models
 - direction: direction message
```

## Live Example
To run live demo with `UploadDocumentGrid` open Xcode and run project with Example target. Then in the Chat -> Uploading File

<img src = "https://user-images.githubusercontent.com/100690555/184587164-7bf9078b-9276-4f86-8d04-704d897dd289.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184587182-5ac90614-1c60-45d5-97f2-6bb0e3249e84.png" width="400" height="650"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
