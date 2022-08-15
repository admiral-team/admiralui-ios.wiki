## Overview
`CurrencyView` - The view for display currency.
`CurrencyCellType` - The style of currency cell. Can be: arrowUp (cell with ArrowDown Image), arrowDown (cell without image. There is an indent from the right edge), empty (cell without image. The position of the cell is at the right edge), none
## Code
```
 CurrencyView(
     currencyText: "USD",
     buyText: "68,85",
     sellText: "69,45",
     image: nil,
     firstCellType: .arrowUp,
     secondCellType: .arrowDown
 )
```

You can create a `CurrencyCellType` by specifying the following parameters in the initializer

```
 - currencyText: String - The text that the currency label displays.
 - buyText: String - The text that the buy label displays.
 - sellText: String - The text that the sell label displays.
 - image: Image? - The image that the image view displays.
 - firstCellType: CurrencyCellType - A value that configures style of buy price.
 - secondCellType: CurrencyCellType - A value that configures style of sell price.
```

## Live Example
To run live demo with `CurrencyCellType` open Xcode and run project with Example target. Then in the Main Page -> Currency 

<img src = "https://user-images.githubusercontent.com/100690555/184593177-d9ae7bc9-a844-4c5d-85e2-e20aa80bc0ad.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184593198-d70c91a9-13bd-42c1-baa5-5d906fab4955.png" width="400" height="650"/>
</br>
<img src = "https://user-images.githubusercontent.com/100690555/184593203-3d6a4748-a0c9-4a1f-bc7f-0ef1e02d544b.png" width="400" height="650"/>
<img src = "https://user-images.githubusercontent.com/100690555/184593209-f4d6e6c3-6bbe-45c6-9c98-db6def223bbf.png" width="400" height="650"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
