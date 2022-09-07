## Overview:
`AdmiralUI` - is a ready-made set of user interface elements.

## Learn how to install AdmiralUI and use:
You can install AdmiralUI by following package managers:
- SPM
- CocoaPods
- Carthage

### Swift Package Manager
#### By UI Xcode:
```
File -> Swift Packages -> Add Package Dependency
```
#### Package.swift:
```
dependencies: [
    .package(url: “https://github.com/admiral-team/admiralui-ios.git”, .upToNextMajor(from: “version”))
]
```  

### CocoaPods
1. Add to Podfile:
* UIKit:
```
pod 'AdmiralTheme', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'branch_name'
pod 'AdmiralUIResources', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'branch_name'
pod 'AdmiralUIKit', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'branch_name'
```
* SwiftUI:
```
pod 'AdmiralTheme', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'branch_name'
pod 'AdmiralUIResources', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'branch_name'
pod 'AdmiralSwiftUI', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'branch_name'
```
* SwiftUI and UIKit:
```
pod 'AdmiralTheme', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'branch_name'
pod 'AdmiralUIResources', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'branch_name'
pod 'AdmiralSwiftUI', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'branch_name'
pod 'AdmiralSwiftUI', :git => 'https://github.com/admiral-team/admiralui-ios.git', :branch => 'branch_name'
```
2. Run command in terminal:
```
pod install
```

### Carthage
1. Add to Cartfile:
```
git "https://github.com/admiral-team/admiralui-ios.git" "main"
```
2. Run command in terminal (updates or builds):
```
carthage update --platform iOS --use-xcframeworks
```
3. Manually add framework to Xcode project:
```
Targets -> General -> Frameworks, Libraries and Embedded Content -> Carthage/Build/AdmiralUI.xcframework
```

## Setup examples
The examples of linked Admiral library are located in the folder:
```
Examples/
```