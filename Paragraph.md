## Class 

A group of text components exists in several variants.

<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193607457-f794e5aa-e094-4b9d-9481-7f9a4ac1f932.svg"/>

***

# Declaration

```
public class Paragraph: UIView, AnyAppThemable
```

# Overview

A group of text components exists in several variants. You have the option to set the paragraph image of using paragraphType property. To change the style of a paragraph, you can use public property of `paragraphStyle`.

## Configure a `Paragraph` with check image:
```
 let pointParagraph = Paragraph()
 pointParagraph.title = "Title"
 pointParagraph.textAligment = .leading
 pointParagraph.paragraphType = .check
```
<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193611233-e2459944-b5f7-4e2c-aca9-2d340ffb71bf.svg"/>

## Configure a `ParagraphView` with leading alignment and point image:
```
 let pointParagraph = Paragraph()
 pointParagraph.title = "Title"
 pointParagraph.textAligment = .leading
 pointParagraph.paragraphType = .point
```
<img width = "300" height = "250" src="https://user-images.githubusercontent.com/100690555/193611393-2fdc5894-22e4-492f-9495-4ceded8fa586.svg"/>

## Contribution

You can help us to find bugs or ask us to add features.
- To start `issue` please use ready-made [templates](https://github.com/admiral-team/admiralui-ios/issues/new/choose).
- To make changes to the repository, you need to create a `fork` of the project, make changes to the code and create a `pull request` in our project. You can read more about this in the [Github documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).