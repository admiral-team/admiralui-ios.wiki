## Class 

LogoTab - A horizontal control that consists of multiple segments, each segment functioning as a discrete image button. The component is used to switch between two or three tabs. It is presented in two versions without additional indentation.

<img src="https://user-images.githubusercontent.com/100690555/190433921-61a39b8c-88b4-4688-9960-96b7deac8acd.svg"/>

***

# Declaration

```
public struct LogoTab: View 
```

# Overview

The component is used to switch between multiple tabs. The library is presented in two versions without additional indents.

# Live example

<img width = "420" height = "700" src="https://user-images.githubusercontent.com/100690555/194069835-d7c25428-c7aa-4876-b205-bca9d9e9b08b.gif"/>

# Configure a `LogoTab`

```
StandardTab(
     images: [Image("YourImage_1"), Image("YourImage_2")],
     selection: .constant(1)
)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).