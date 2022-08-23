# AdmiralUIResources
Библиотека ресурсов состоящая из наборов шрифтов - FontPalette, цветов - ColorPalette и изображений - Assets, Symbols. Библиотека используется как часть библиотек AdmiralUIKit и AdmiralSwiftUI.

## FontPalette
Набор шрифтов для компонентов библиотек AdmiralUIKit и AdmiralSwiftUI.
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
### AColor
Базовый класс цветоа. AColor содержит три доступных инициализатора.<br>
Первый позволяет проинициализировать объект с помощью параметров rgb. Скриншот:
<img width="726" alt="Снимок экрана 2022-08-23 в 10 58 17" src="https://user-images.githubusercontent.com/66259778/186105141-fadbfaf7-75ec-4a3c-ba8f-11475e40344b.png">
Второй с помощью параметра Hex. Скриншот:

