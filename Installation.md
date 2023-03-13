# Learn how to install AdmiralUI
You can install `AdmiralUI` by following package managers:
- `SPM`
- `CocoaPods`

### Swift Package Manager
#### By UI Xcode:
```
File -> Swift Packages -> Add Package Dependency
```
<img width="447" alt="Снимок экрана 2023-03-10 в 12 07 43" src="https://user-images.githubusercontent.com/100690555/224619940-e2304e55-b45d-4a9f-89b4-f4781e5bc1b6.png">

#### Package.swift:
```
dependencies: [
    .package(url: “https://github.com/admiral-team/admiralui-ios.git”, .upToNextMajor(from: “version”))
]
```  

#### Choice Frameworks:
* If you need UI components for UIKit, you must add library **AdmrialUIKit**.
* If you need UI components for SwiftUI, you must add library ** AdmiralSwiftUI**.
* If you need resource such as images, you must add library ** AdmiralUIResources**.
* If you need use color themes and service for dynamic change, you must add library ** AdmiralTheme**.
<img width="627" alt="Снимок экрана 2023-03-13 в 10 06 06" src="https://user-images.githubusercontent.com/8963238/224631668-444afd7f-6720-4741-8cdb-ec9d087d3230.png">


### CocoaPods
1. Add to Podfile:
* UIKit:
```
pod 'AdmiralTheme', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'main'
pod 'AdmiralUIResources', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'main'
pod 'AdmiralUIKit', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'main'
pod 'AdmiralCore', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'main'
```
* SwiftUI:
```
pod 'AdmiralTheme', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'main'
pod 'AdmiralUIResources', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'main'
pod 'AdmiralCore', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'main'
pod 'AdmiralSwiftUI', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'main'
```
* SwiftUI and UIKit:
```
pod 'AdmiralTheme', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'main'
pod 'AdmiralUIResources', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'main'
pod 'AdmiralSwiftUI', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'main'
pod 'AdmiralUIKit', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'main'
pod 'AdmiralCore', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'main'
```
2. Run command in terminal:
```
pod install
```

