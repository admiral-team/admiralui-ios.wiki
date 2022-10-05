## Class 

The component that let users select a date, or a range of dates

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190436294-5567e189-cd3b-4b7f-ae24-6d4a1140b77b.svg"/>

***

# Declaration

```
public struct CalendarView: View
```

# Live example

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/100690555/194032511-391f6204-2c37-4650-bc33-c72091c7eda6.gif"/>

# Overview

This component is presented in two versions: Vertical Mode and Horizontal Mode. Additionally, you can configure parameters
 such as the locale, start date, end date, selected start date, selected end date, the date month that will appear when the calendar appears, and disabled dates after a certain date.

The vertical calendar can be scrolled vertically, presented in the form of a table and divided into sections. Each section is a specific month.

# Configure a `CalendarView` vertical

```
CalendarView(
     type: .vertical,
     startDate: startDate,
     endDate: endDate,
     selectedStartDate: $selectedStartDate,
     selectedEndDate: $selectedEndDate,
     monthYearDate: Date(),
     notActiveAfterDate: Date()
)
.onChange(of: selectedStartDate, perform: { (_) in })
.onChange(of: selectedEndDate, perform: { (_) in })
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).