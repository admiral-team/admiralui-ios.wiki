## Class 

A view that displays a calendar with date-specific decorations, and provides for user selection of a single date or multiple dates.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194424374-c490f86b-46e4-4a96-93a7-70848f218c2e.svg"/>

***

# Declaration

```
public class CalendarView: UIView, AnyAppThemable
```

# Overview

Use a calendar view to show users specific dates that have additional information (for example, scheduled events) using decorations that you customize. You can also use a calendar view for users to select one specific date, multiple dates, or no date. Calendar can be two types: vertical and horizontal. Vertical calendar contains month views and it scrollable vertical. Horizontal calendar is complex element, which contains header, week view and month view. Header contains arrows buttons for switching months and button with year for changing year.

# Live example

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/100690555/194031722-2fb61b95-410b-403f-ae9a-9c97306d873e.gif"/>

<img width = "400" height = "700" src="https://user-images.githubusercontent.com/8963238/195098027-30366ed5-9692-4bcb-b433-5b8ca8db8ff5.gif"/>

# Configure a vertical calendar view

For configuration vertical calendar view need set type vertical in constructor, also set _CalendarDataSource_ and _CalendarDelegate_ delegates and after call method reload data.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194425604-8ec3ea63-2574-4e58-bbcc-cf20779c9e64.svg"/>


```
let calendarView = CalendarView(type: .vertical)
calendarView.calendarDataSource = self
calendarView.reloadData()
```

After you must implementation two property from protocol _CalendarDataSource_.

```
var startDate: Date = {
   let formatter = DateFormatter()
   formatter.dateFormat = "yyyy MM dd"
   formatter.timeZone = TimeZone(identifier: "UTC")
   let date = formatter.date(from: "2020 12 01") !! fatalError("Invalid date")
   return date
}()

var endDate: Date = Date()
```

If you want set point by bottom in number of month, you need use property _pointDates_.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194426195-f26bc89d-0e0b-4083-9ebd-e944dd9d9e5f.svg"/>

```
calendarView.pointDates = [Date()]
```

If you want to set from what date to make inactive dates, then use property _notActiveAfterDate_. For example, you want that user can't select date in future.

```
calendarView.notActiveAfterDate = Date()
```

# Configure a horizontal calendar view

For configuration horizontal calendar view need set type horizontal in constructor, also set _CalendarDataSource_ and _CalendarDelegate_ delegates and after call method reload data.

<img width = "400" height = "300" src="https://user-images.githubusercontent.com/8963238/194427208-d2f31ebf-fd1e-4f7c-9aa7-9fac27c8fcad.svg"/>

```
let calendarView = CalendarView(type: .horizontal)
calendarView.calendarDataSource = self
calendarView.reloadData()
```

Horizontal calendar view setting the same as vertical calendar.

# Handle date selection

For handling date selection need set property calendarDelegate. CalendarDelegate is interface for handling date selection.

```
calendarView.calendarDelegate = self
```

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
