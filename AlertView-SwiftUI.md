## Struct 

An object that displays an alert message.

<img src="https://user-images.githubusercontent.com/100690555/193041605-940ad0ae-202b-4eec-8dcd-976b65211644.svg"/>

***

# Declaration

```
public struct AlertView: View 
```

# Overview

Use this class to configure alerts and action buttons with the message that you want to display and the actions from which to choose.

# Configure a `AlertView`

To configure AlertView pass title, image and message. 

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

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).