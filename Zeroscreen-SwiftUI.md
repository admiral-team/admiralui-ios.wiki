## Struct 

The component is used to attract the user's attention as a message. A view with title, subtitle and image.

<img width = "300" height = "600" src="https://user-images.githubusercontent.com/100690555/193043914-608ef43f-fcd3-43b0-a319-b0a467885f33.svg"/>

***

# Declaration

```
public struct ZeroScreenView: View
```

# Overview

Pop-ups over content often include a short informative message, an illustration, and action buttons. In the library, the component is presented in several variants and several dimensions

The component is often used for the welcome screens of the application and to introduce the user to the functionality. In the library, the component is presented in two versions, the difference of which lies in the design of the “Next” button. It is also possible to turn off any of the attributes in the layers and replace the illustration with any of the ones presented in the library.

# Configure a `ZeroScreenView `
```
ZeroScreenView(
  image: Image(uiImage: PrivateAsset.Custom.Informers.question.image),
  title: "Title Center",
  subtitle: "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",
  buttonTitle: "Ok",
  buttonAction: {}
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).