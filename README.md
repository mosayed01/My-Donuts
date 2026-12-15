# My Donuts

Donut shop UI built with Kotlin and Jetpack Compose using local sample data.

Follow the onboarding screens into the catalog, then select a donut to inspect its details. Local sample data makes the UI independent of a store backend. Compare the home state with `DonutDetailsViewModel` to see where each screen handles its own data.

**DataSource → HomeViewModel → Home screen → Donut details**

[Read the HomeViewModel source](app/src/main/java/com/mooncake/mydonuts/presntation/screens/home/HomeViewModel.kt)

## Local development

Open the project in Android Studio with Android SDK 33 installed. Use the included Gradle wrapper from the repository root.

```sh
bash gradlew :app:assembleDebug
bash gradlew :app:testDebugUnitTest
bash gradlew :app:installDebug
```

The last command requires a connected device or emulator running Android API 24 or later.
