## Class 

An input field with an informer. It is necessary if additional information may be required to fill in the field correctly.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190428086-75d66931-6883-4496-8cbb-c52b0bae1956.svg"/>

***

# Declaration

```
public struct CustomSwitch: View
```

# Overview

Input field with informer. Required if additional information can be assigned to fill. Layers have the ability to enable/disable elements.

It stands out at the top of the page on mobile devices and at the top of the page on tablets, and disappears automatically on timeout.
There can be several components towards each other if they meet together, overlapping each other. A toast without a button is visible for 3 seconds. Action button toast - 7 seconds. Also, the toast can be with or without a closure.

# Configure a `SmallInformer `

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