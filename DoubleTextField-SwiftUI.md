# Design 

An object that displays two editable text fields

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/190215350-2fca3652-cc4f-4ed8-badf-c274ebc47229.svg" /> 


# Declaration

```
class DoubleTextField @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : ConstraintLayout(context, attrs, defStyleAttr), ThemeObserver
```

# Overview

Complex element contains two textfield which inheritance class TextField. Also you can set width relation between textfields.

# Live example

<img width = "500" height = "700" src="https://user-images.githubusercontent.com/100690555/194083026-25500164-d4b4-45a1-89b4-31f017c972a9.gif"/> 


# Configure a `DoubleTextField` with 50/50 dimension

```
<com.admiral.uikit.components.textfield.DoubleTextField
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:admiralLeftIcon="@drawable/admiral_ic_edit_outline"
    app:admiralLeftTextOptional="@string/text_fields_optional_label"
    `app:admiralRatio="equal"`
    app:admiralRightIcon="@drawable/admiral_ic_edit_outline"
    app:admiralRightTextOptional="label"
    app:admiralTextAdditional="Additional text" />
```

# Configure a `DoubleTextField` with 70/30 dimension 

```
<com.admiral.uikit.components.textfield.DoubleTextField
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:admiralLeftIcon="@drawable/admiral_ic_edit_outline"
    app:admiralLeftTextOptional="@string/text_fields_optional_label"
    `app:admiralRatio="bigLeft"`
    app:admiralRightIcon="@drawable/admiral_ic_edit_outline"
    app:admiralRightTextOptional="label"
    app:admiralTextAdditional="Additional text" />
```

# Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).