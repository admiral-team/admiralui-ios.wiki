## Class 

The component that let users select a date, or a range of dates

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190436479-c5e0f4d8-0e49-497d-b51e-c42b40752b08.svg"/>

***

# Declaration

```
public struct CalendarView: View
```

# Live example

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/100690555/194031722-2fb61b95-410b-403f-ae9a-9c97306d873e.gif"/>


# Overview

This component is presented in two versions: Vertical Mode and Horizontal Mode. Additionally, you can configure parameters
 such as the locale, start date, end date, selected start date, selected end date, the date month that will appear when the calendar appears, and disabled dates after a certain date.

 A horizontal calendar is a display of the month. Switching between months and years is carried out using the left and right buttons. You can also switch between months using picker view.

# Configure a `CalendarView` horizontal

```
CalendarView(
     type: .horizontal,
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