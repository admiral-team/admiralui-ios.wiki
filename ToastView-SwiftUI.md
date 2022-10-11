## Class 

An input field with an informer. It is necessary if additional information may be required to fill in the field correctly.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190428086-75d66931-6883-4496-8cbb-c52b0bae1956.svg"/>

***

# Declaration

```
public struct ToastView: View
```

# Overview

A view notify the user of a changing information. It has image or circle timer view, text, link button for get more information and close button for remove notification from screen.

Toast view can be of two types.

The first type is default type for presenting on top screen and after some time view will close. This type serves for presenting important information. For example it can be message about error connection or message from friend.


<img width = "700" height = "400" src="https://user-images.githubusercontent.com/8963238/193405114-0c0e8fd2-e213-4a04-81c2-8e52ea0a6dff.svg"/>


The second type is action type for presenting on bottom screen and toast view contain timer for presenting when view will close. It type allow cancel action while view don't close.


<img width = "700" height = "400" src="https://user-images.githubusercontent.com/8963238/193405742-70d4f8dd-e858-4014-963f-ff7659acb830.svg"/>

# Live example

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/8963238/195115000-ff07cc1c-0e50-4951-a436-40007bbf99be.gif"/>
<img width = "400" height = "700" src="https://user-images.githubusercontent.com/8963238/195115333-ab1e9520-3d59-40cb-906d-4186824ff117.gif"/>

# Configure a `ToastView`

```
ToastView(
     title: "At break point",
     linkText: "Link Text",
     linkAction: {},
     imageType: .info,
     imageColorType: .info,
     closeAction: {},
     type: .default
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).