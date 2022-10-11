## Struct 

A group of text components exists in several variants.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193607457-f794e5aa-e094-4b9d-9481-7f9a4ac1f932.svg"/>

***

# Declaration

```
public struct ParagraphView: View
```

# Overview

A group of text components exists in several variants

## Configure a `ParagraphView` with leading alignment  and check image:
```
 ParagraphView(
   title: "Title",
   paragraphImageType: .check,
   textAligment: .leading,
   paragraphStyle: .primary
 )
```
<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193611233-e2459944-b5f7-4e2c-aca9-2d340ffb71bf.svg"/>

## Configure a `ParagraphView` with leading alignment and point image:
```
 ParagraphView(
   title: "Title",
   paragraphImageType: .point,
   textAligment: .leading,
   paragraphStyle: .secondary
 )
```
<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193611393-2fdc5894-22e4-492f-9495-4ceded8fa586.svg"/>

## Configure a `ParagraphView` with leading alignment:
```
 ParagraphView(
   title: "Title",
   textAligment: .leading,
   paragraphStyle: .primary
 )
```
<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193611503-cb34bf30-57ce-420a-8dee-8400e62bcef2.svg"/>

## Configure a `ParagraphView` with center alignment:
```
 ParagraphView(
   title: "Title",
   textAligment: .center,
   paragraphStyle: .secondary
 )
```
<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193611601-01ed5a12-6739-4c0d-90ea-7927dcbcd0c2.svg"/>

## Configure a `ParagraphView` with center alignment and custom trailing image:
```
 ParagraphView(
   title: "Title",
   trailingImage: Image("Your image"),
   textAligment: .center,
   paragraphStyle: .secondary
 )
```
<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193611683-4364d646-5bca-4707-bb3c-8a24343342af.svg"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).