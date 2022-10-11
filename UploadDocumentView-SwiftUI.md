## Struct 

A view with progress indicator, title, status and file information.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193515043-ab3b2980-200b-4f7c-b605-fc2e1fa1ae4f.svg"/>

***

# Declaration

```
public struct UploadDocumentView: View
```

# Overview

The component that presents a view with loader for uploading and downloading tasks.

# Live example 

<img width = "400" height = "80" src="https://user-images.githubusercontent.com/100690555/195085572-df6db3f9-c656-4bf7-b98c-c224c5cd970a.gif"/>

# Configure a Upload Document 

To create an upload document create the model with parameters 

```
let testModel = UploadDocument(
   state: .default,
   direction: .left,
   fileName: "File.pdf",
   fileSize: "65,6 МБ",
   time: "14:52",
   status: .sent
)
UploadDocumentView(model: testModel)
```

*** 

Active the uploading progress indicator by changing state to .loading

```
let testModel = UploadDocument(
   state: .loading,
)
UploadDocumentView(model: testModel)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).