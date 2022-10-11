## Struct 

A view with background image with progress indicator and chat status.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193515087-936bfa5b-ade6-49c9-874a-cbc2c31b1b6f.svg"/>

***

# Declaration

```
public struct UploadImageView: View
```

# Overview

The component displays sent and received messages containing photos with progress indicators and chat status. 

# Live example

<img width = "256" height = "136" src="https://user-images.githubusercontent.com/100690555/195087341-235f4bc8-d901-4ee0-b070-9c30b1571f2a.gif"/>

# Configure a `UploadImageView`

```
let testModel = UploadImageModel(
  isLoading: .constant(false),
  time: "14:52",
  backgroundImage: nil,
  uploadStatus: .read
)
UploadImageView(model: testModel, cornersStyle: .rightSide)
```

***

Active the progress indicator

```
let testModel = UploadImageModel(
  isLoading: .constant(true)
)
UploadImageView(model: testModel, cornersStyle: .rightSide)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).