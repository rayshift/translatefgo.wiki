## Shizuku + Xamarin

1. Clone https://github.com/RikkaApps/Shizuku-API into Android Studio and configure your workspace until you can compile everything
2. Build .aars for the aidl, api, provider and shared modules - gradle tab on the right - click the project - other - "buildDebugAar" for debug and "assembleRelease" for release .aars
3. Pull these into 4 different Android Bindings Library (Xamarin) - yes they have to be 4 different ones - set .aar file Build Action to LibraryProjectZip
4. Create new android module in Android Studio. Due to this bug https://github.com/xamarin/xamarin-android/issues/3378 you cannot write the privileged code in C#/Xamarin, it has to be written in Java (but it can be a simple wrapper to Java functions).
5. Create .aidl
6. Create Service to implement .aidl

Rest todo