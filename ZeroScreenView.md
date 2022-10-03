## Class 

A view contains image, title label, subtitle label and button.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/193419350-86446bc7-6948-4d56-b224-980d026b4373.svg"/>

***

# Declaration

```
open class ZeroScreenView: UIView, AnyAppThemable 
```

# Overview

Zero screen view serves in case that no information. For example user choice filter parameters. If result of filtering is empty you can show this screen.

# Configure a Zero screen view
For configuration to zero screen view need set image, title, subtitle and title for button.

```
let zeroScreen = ZeroScreenView(image: UIImage(),
                                title: "Title",
                                subTitle: "SubTitle",
                                buttonTitle: "ButtonTitle")
```

# Handle a tap button
For handling tap to button need set delegate.

```
zeroScreen.delegate = self
```

Method _didTapButton_ for recognising tap button in protocol _ZeroScreenViewDelegate_.

```
func didTapButton(_ zeroScreenView: ZeroScreenView)
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
