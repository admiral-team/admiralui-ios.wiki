# Overview
A set of icons and fonts used in the AdmiralUIKit and AdmiralSwiftUI libraries. 
You can also use the AdmiralUIResources library separately in your project.

## Font
AdmiralUIResources uses the San Francisco Font
You can read more about it on the website https://developer.apple.com/fonts

Before using the library fonts, you need to register the fonts in the AppDelegate class in the didFinishLaunchingWithOptions function.
### Example:
<img width="1153" alt="Снимок экрана 2022-09-23 в 18 11 18" src="https://user-images.githubusercontent.com/66259778/192610863-1d8a3c5c-8397-43cf-8162-be8b8dd8f810.png">
<br>
For the convenience of using font styles, access is implemented through the public enum FontFamily
### Example:
<img width="1165" alt="Снимок экрана 2022-09-27 в 21 29 57" src="https://user-images.githubusercontent.com/66259778/192611141-51b4accd-71c0-4978-a3f0-0c67a789829a.png">

### AFont
Базовый класс шрифта. Публичные параметры доступные для инициализации показаны на скриншоте ниже:
<br>
<img width="377" alt="Снимок экрана 2022-08-22 в 13 42 07" src="https://user-images.githubusercontent.com/66259778/185903829-db8852bd-7938-4500-9cce-d472c10aee3a.png">
<br>
AFont содержит публичные вычисляемые свойства: 
<br>
_uiFont_ - возвращает UIFont для UIKit  
_swiftUIFont_ - возвращает uiFont для SwiftUI  
<br>

FontPalette содержит публичные свойства цветов доступные для инициализации, скриншот:
<img width="322" alt="Снимок экрана 2022-08-22 в 14 04 47" src="https://user-images.githubusercontent.com/66259778/185906960-b4d68063-9e7b-47db-9b31-8f5ddaa56f14.png">
<br>
Так же FontPalette имеет синглтон `default` в котором проинициализированы все свойсва по умолчанию. Скриншот:
<br>
<img width="1197" alt="Снимок экрана 2022-08-22 в 14 57 57" src="https://user-images.githubusercontent.com/66259778/185916070-9c39731f-fc5b-40d9-9c78-665a7f341671.png">

## ColorPalette
Набор цветов для компонентов библиотек AdmiralUIKit и AdmiralSwiftUI.
<br>
ColorPalette содержит два статических свойства которое содержат ColorPalette в вариантах для темной и светлой темы 

### AColor
Базовый класс цветоа. AColor содержит три доступных инициализатора.<br>
Первый позволяет проинициализировать объект с помощью параметров rgb. Скриншот:
<img width="726" alt="Снимок экрана 2022-08-23 в 10 58 17" src="https://user-images.githubusercontent.com/66259778/186105141-fadbfaf7-75ec-4a3c-ba8f-11475e40344b.png">
<br>
Второй с помощью параметра Hex. Скриншот:
<img width="922" alt="Снимок экрана 2022-08-23 в 11 09 13" src="https://user-images.githubusercontent.com/66259778/186106577-4938875d-be1f-48f8-9a42-8e8a4c81950d.png">
<br>
Третий с помощью UIColor. Скриншот:
<img width="603" alt="Снимок экрана 2022-08-23 в 11 10 05" src="https://user-images.githubusercontent.com/66259778/186106772-68be95da-83e3-4399-ae30-3cea76469c5e.png">
<br>
Публичная функция withAlpha позволяет получить AColor с прозрачностью заданной в параметре функции alpha: CGFloat.
### ColorPaletteStyle 
Публичный enum с параметрами light, dark

## Asset
Enum содержащий наборы картинок по категориям: Category, Communication, Documents, Finance, Location, Redact, Security, Service, System
<br>
Каждая картинка представлена в двух видах: Outline и Solid
<br>
Пример создания изображения из Assets для UIKit и SwiftUI
<img width="536" alt="Снимок экрана 2022-08-23 в 15 28 29" src="https://user-images.githubusercontent.com/66259778/186159687-3baff232-61a6-4333-a155-9a4919dd9cf3.png">
<img width="457" alt="Снимок экрана 2022-08-23 в 15 35 58" src="https://user-images.githubusercontent.com/66259778/186159746-61fdc567-5389-44fd-bde3-7fc742067041.png">

## AssetSymbol
Enum содержащий наборы символов по категориям: System, Service, Security, Location, Finance, Documents, Communication, Category
<br>
Каждая картинка представлена в двух видах: Outline и Solid
<br>
Пример создания изображения из Assets для SwiftUI
<img width="362" alt="Снимок экрана 2022-08-23 в 15 42 07" src="https://user-images.githubusercontent.com/66259778/186160781-e45861bc-277a-4f0a-9f32-9f3e567046b3.png">
