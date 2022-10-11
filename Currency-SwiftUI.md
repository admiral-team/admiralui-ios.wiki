## Class 

An object that display any tabular data.

<img width = "400" height = "400" src="https://user-images.githubusercontent.com/100690555/194095198-d30b8825-b448-4b55-bc47-5f33b652dfbb.svg"/> 

***

# Declaration

```
public struct CurrencyView: View
```

# Overview

The component is mainly used to display exchange rates, but it can also be used to display any tabular data. It is possible to change the number of lines in layers. You can also select any display of rows with icons through the right panel.

# Live example

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/100690555/194097673-5792e9d2-0e17-44fc-a082-a118ecf3b6b7.gif"/> 

# Configure a default `CurrencyView`

```
CurrencyView(currencyText: "USD", buyText: "8,65", sellText: "8,88")
```

# Configure an icons with flags `CurrencyView`

```
CurrencyView(
   currencyText: "USD",
   buyText: "68,65",
   sellText: "67,88",
   image: Image(uiImage: Asset.Currency.usa.image),
   firstCellType: .arrowUp,
   secondCellType: .arrowUp
)
```

# Configure an icons `CurrencyView`

```
CurrencyView(currencyText: "USD", buyText: "8,65", sellText: "8,88", firstCellType: .arrowUp, secondCellType: .arrowUp)
```

# Configure a flags `CurrencyView`

```
CurrencyView(currencyText: "CNY", buyText: "68,65", sellText: "67,88", image: Image(uiImage: Asset.Currency.china.image))
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).