## Class 

The component that presents background image with loader for uploading and downloading tasks that contains photos.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193515087-936bfa5b-ade6-49c9-874a-cbc2c31b1b6f.svg"/>

***

# Declaration

```
public final class UploadImageView: UIView, AnyAppThemable
```

# Overview

The component displays sent and received messages containing photos.

# Configure a `UploadImageView` with loading state

```
let uploadImageView = UploadImageView()
uploadDocumentView.state = .loading
uploadDocumentView.trackProgressStyle = .default
uploadDocumentView.image = UIImage()
```

# Configure a `UploadImageView` with default state

```
let uploadImageView = UploadImageView()
uploadDocumentView.state = .default
uploadDocumentView.trackProgressStyle = .default
uploadDocumentView.image = UIImage()
```

<img width = "232" height = "114" src="https://user-images.githubusercontent.com/100690555/194315901-a9342ca7-80ad-49ab-8286-71aeef3c23ac.svg"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).