## Class 

A custom control that toggles between on and off states.

<img width = "200" height = "150" src="https://user-images.githubusercontent.com/100690555/190433637-76f3f4c6-2ef3-4597-bf7b-e60cb4896a91.svg"/>

***

# Declaration

```
public struct CustomSwitch: View
```

# Overview

Switch Used in situations where it is necessary to switch between two equivalent states or enable a function. A view in the Default, Active, Disabled, and Disabled Active states. You can also select both separately and with text or on the right (individual components).

# Live example

<img width = "420" height = "700" src="https://user-images.githubusercontent.com/100690555/194072005-6b340967-e125-467e-a312-cbb88f1a9c60.gif"/>


# Configure a `CustomSwitch `

```
@State private var isOn: Bool = true
CustomSwitch(isOn: $isCustomSwitchOn)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).