+++
title = "Self-learning"
date = 2026-11-13T09:00:00+09:00
draft = false
weight = 10
+++

*Required · Engineering*

Identify a portion of your tech tutorial that you developed.

1. Describe the technology that the tutorial addresses and how it fits into your project.

**Tech Tutorial**
I was responsible for the slides covering how Flutter fits our project needs, outlining the workflow for an app that uses Flutter, and walking through how to set up and run a Flutter app. I also looked into the structure of Dart language and how Flutter makes UI design with Dart easier. 

Dart is a client-optimized OOP language. Flutter is a UI toolkit that can be used for mobile, web, and desktop development using a single codebase. It makes building visuals simple through widgets, layout tools, and features such as hot reloading. Built-in widgets can be used for common features that would be desirable on a mobile app like text, buttons, and images, so it is fairly easy to work with for UI design. ​Hot reloads are a particularly cool feature that allow you to see new code changes while still running the app by using Just-In-Time (JIT) compilation. Applications built using Flutter are both JIT and Ahead-Of-Time (AOT) compiled. 

Flutter keeps track of current processes and connects with the backend through state management. It communicates with the backend using an API.
<img width="561" height="313" alt="Screenshot 2026-12-02 at 5 43 47 AM" src="https://github.com/user-attachments/assets/6a548f74-d601-42e7-a95a-2bf7dd5a535e" />
The overall workflow for a Flutter app is User -> Flutter -> State Management -> API -> Backend -> Database -> Backend -> API -> State Management -> Flutter -> User​. 
<img width="854" height="482" alt="Screenshot 2026-12-02 at 5 44 48 AM" src="https://github.com/user-attachments/assets/b0bb5a2d-f446-4861-ad6f-1feaa5600f16" />

The major reason we picked Flutter for frontend development is that it is designed to be used for cross-platform apps. For our project, we want a mobile app that works for both iOS and Android. Flutter allows for this with near-native performance and a single, streamlined codebase for any set of platforms it supports. Flutter is also very user-friendly for UI development because it uses widgets.​

To set up Flutter on Visual Studio Code :
- Get Flutter extension, install SDK, and create project
- Verify your setup by running `flutter doctor`, which checks your development environment and reports missing dependencies, misconfigurations, and required setup steps​.
  - To use Flutter for mobile app development, you just have iOS SDK and Android SDK (or just one if you are only developing for iOS or Android).
<img width="855" height="478" alt="Screenshot 2026-12-02 at 5 45 57 AM" src="https://github.com/user-attachments/assets/0529a8ca-0781-4658-968e-0f0bf6d1e289" />
- To run the app, first run `flutter pub get` to download and install all external packages and dependencies in the project's pubspec.yaml file that are not installed. Then, the command `flutter run` will run the app.

Full presentation:
[Presentation.pptx](https://github.com/user-attachments/files/35739067/Presentation.pptx)

2. Evaluate how useful the tool was in your work. What were its strengths and weaknesses, especially in comparison with other tools you have used?
It was extremely useful because we used it for all front-end development. It took a while to get used to the syntax of Dart, especially because I was not used to Flutter's setup and widget system. Because it is higher-level, the syntax, structure, and names of important instructions can be difficult to keep track of. Messy code causes major readability issues for this reason. However, the structure is very intuitive in terms of how it translates to app functionalities. Graphics are very easy to add, even with minimal design skills. Testing front-end is also made pretty simple because there are so many tools for it included in Flutter SDK. The flutter_test package can be used for unit and widget testing. The integration_test package and the recommended third-party patrol package can be used together for full end-to-end testing. 

3. Identify one particular sticking point to using this technology that you would want your team to know about when adopting the tool, and how you resolved it.
Setting it up for the first time takes a while because there are a lot of required dependencies. Additionally, the more platforms you want to be able to run it on, the more additional tools you need. It also can be unclear if you haven't fully set up a tool until it is time to run the app. For example, when checking dependencies, it was not immediately clear that after downloading Android Studio, I still needed Xcode. More setup was also required within Xcode and Android Studio before running the app. I resolved this, as well as issues I mentioned in the question above this, through quick additional research and patience. Flutter Docs are also open-source and very helpful.
