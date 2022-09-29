## Class 

The component that presents a warning message to the user with diffrent options.

<img src="https://user-images.githubusercontent.com/100690555/193041605-940ad0ae-202b-4eec-8dcd-976b65211644.svg"/>

***

# Declaration

```
public struct AlertView: View 
```

# Overview

Pop-ups over content often include a short informative message, an illustration, and action buttons. In the library, the component is presented in several variants and several dimensions

Custom alert is used in cases of attracting the user's attention. In the library, the component is presented in two similar versions, one of which is an alert with the ability to use an illustration, and the other with the ability to use an icon. It is also possible to disable any of the attributes in the layers.

# Configure a `AlertView`

```
AlertView(
   image: Image(uiImage: Asset.Documents.Solid.accountDetailSolid.image),
   title: "Заголовок в одну или две строки",
   message: "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.",
   buttonTitle: "Действие",
   buttonAction: {},
   additionalButtonTitle: "Альтернативное действие",
   additionalButtonAction: {}
)
```

## Initializer parameters:

 - title: String? - Title label text.
 - message: String? - Message label text.
 - image: UIImage? - An image of imageView..
 - actions: String - The actions that the user can take in response to the alert or action sheet..
 - messageLabelTextAlignment: String - Message label text alignment..
 - messageFont: String - Message label font style..
 - titleFont: String - Title label font style.
 - messageTextColor: String - Message label text color..
 - titleTextColor: String - Title label text color.


## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).