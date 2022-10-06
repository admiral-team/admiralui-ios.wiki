## Class 

A view that that presents a view container for `UploadDocumentView`

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/194317130-96f348b8-808d-4160-869f-87c5bd3fadb2.svg"/>

***

# Declaration

```
public struct UploadDocumentGrid: View
```

# Overview

The component displays grid view with number of `UploadDocumentView` components. This view can be located at the right edge and left edge. 

The construction of this component occurs by passing number of models which are called `UploadDocument`. You can also set the time and status of this component by setting public propertiers.

# Live demo

<img width = "420" height = "700" src="https://user-images.githubusercontent.com/100690555/194352580-e831483f-62bc-47e7-91a7-01644a05a068.gif"/>

# Configure a `UploadDocumentGrid`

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

# Changing the state of items 

```
let testModelThree = UploadDocument(
   style: .accent,
   progressStyle: .accent,
   state: .loading,
   fileName: "At breakpoint boundaries, mini units divide.pdf",
   fileSize: "65,6 МБ",
   time: "14:52"
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).