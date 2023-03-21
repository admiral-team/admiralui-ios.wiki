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
* If you need UI components for SwiftUI, you must add library **AdmiralSwiftUI**.
* If you need resource such as images, you must add library **AdmiralUIResources**.
* If you need use color themes and service for dynamic change, you must add library **AdmiralTheme**.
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

### Nexus 

#### 1. Add file `.netrc` to the home directory to store your credentials for private repository in Nexus.

#### 2. Add url, username and password to the `.netrc` and save:

<img width="680" alt="Снимок экрана 2023-03-17 в 18 11 58" src="https://user-images.githubusercontent.com/100690555/225945133-4410ede2-e6e1-4f72-b4c4-0f3cd6c07ed9.png">

You should ask the admin for a Nexus link.

#### 3. Create package and add it to the project:

<img width="583" alt="Снимок экрана 2023-03-17 в 18 14 56" src="https://user-images.githubusercontent.com/100690555/225945829-d05f6d1d-1581-4c0d-a173-67479f328801.png"></br>

<img width="598" alt="Снимок экрана 2023-03-17 в 18 16 35" src="https://user-images.githubusercontent.com/100690555/225946194-f7533c04-7fab-4eb9-b2b3-770f89d14b36.png">


Don't forget to add created package to the `FrameWorks, Libraries and Embedded Content` in general settings of your target:</br>

<img width="696" alt="Снимок экрана 2023-03-17 в 18 18 22" src="https://user-images.githubusercontent.com/100690555/225946779-c5f0fb1f-fba6-4910-9303-6f3c8156eedd.png">


#### 4. Modify the package.json file of created package: 

```swift
  import PackageDescription

  let admiralSwiftUI: Target = .binaryTarget(
    name: "AdmiralSwiftUI",
    url: "the url path of the zip archive",
    checksum: "the sha256 hash"
  )

  let admiralTheme: Target = .binaryTarget(
    name: "AdmiralTheme",
    url: "the url path of the zip archive",
    checksum: "the sha256 hash"
  )

  let admiralCore: Target = .binaryTarget(
    name: "AdmiralCore",
    url: "the url path of the zip archive",
    checksum: "the sha256 hash"
  )

  let admiralUIRessources: Target = .binaryTarget(
    name: "AdmiralUIResources",
    url: "the url path of the zip archive",
    checksum: "the sha256 hash"
  )

  let package = Package(
    name: "Admiral",
    platforms: [
        .iOS(.v13),
    ],
    products: [
        .library(
            name: "Admiral",
            targets: [
                "Admiral",
                "AdmiralCore",
                "AdmiralUIResources",
                "AdmiralTheme",
                "AdmiralSwiftUI"
            ]
        ),
    ],
    dependencies: [
    ],
    targets: [
        .target(
            name: "Admiral"
        ),
        admiralSwiftUI,
        admiralTheme,
        admiralUIRessources,
        admiralCore
    ]
  )
```

The `checksum` of the `binaryTarget` can be found in package info <strong>sha256</strong>:</br>

<img width="1464" alt="Снимок экрана 2023-03-17 в 18 30 11" src="https://user-images.githubusercontent.com/100690555/225950279-6e241a04-9c1e-458b-bf66-55ae14f65f5b.png">


#### 5. Build the project and run.

