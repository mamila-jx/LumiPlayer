This GitHub repository contains documentation only.

The full source code is hosted on Codeberg [https://codeberg.org/mamila/LumiPlayer](https://codeberg.org/mamila/LumiPlayer), an EU-based hosting service, chosen for data sovereignty and security considerations.



# LumiPlayer

**A modern, customizable Android media player UI built with Jetpack Compose and Media3 (ExoPlayer)** 

---

## Overview

**LumiPlayer** is a fully customizable and lightweight media player UI component for Android apps using Jetpack Compose. It was developed as a fun side project. The library is modular, follows MVVM with unidirectional data flow, and supports Picture-in-Picture and rich player configuration.


---

##  Features

-  Built on **Media3 (ExoPlayer)** for reliable media playback
-  Custom UI written in **Jetpack Compose**
-  MVVM architecture with `ViewModel`, `State`, and sealed event classes
-  Easy configuration via `PlayerViewConfiguration.kt`
-  Picture-in-Picture (PiP) support
   Pluggable `PlayerListener` for event callbacks
-  Compose Previews for UI components
-  Published to **JitPack**

---

##  Architecture

- **Language**: Kotlin
- **UI**: Jetpack Compose
- **Playback**: Media3 (ExoPlayer)
- **Pattern**: MVVM + Unidirectional Data Flow
- **Modules**:
  - `model/`: domain models (`MediaFile`, `MediaChapter`)
  - `player/`: controller, state, events, and `ViewModel`
  - `views/`: reusable Compose UIs
  - `configuration/`: player settings, PiP, etc.
  - `theme/`: custom theming

---

##  Getting Started

### Add Dependency (via JitPack)

In your **`settings.gradle`**:

```
dependencyResolutionManagement {
    repositories {
        ...
        maven { url = uri("https://jitpack.io") }
    }
}

```
In the app's `build.gradle`:

```kotlin
dependencies {
    implementation("")
}

```

Then you can use the Player Screen calling 
```kotlin
fun PlayerScreen(
    mediaFiles : List<MediaFile>,
    viewModel: PlayerViewModel,
    playerViewConfiguration: PlayerViewConfiguration = PlayerViewConfiguration(),
    loadingView: @Composable (BoxScope.() -> Unit) ? = null,
    errorView: @Composable (BoxScope.() -> Unit) ? = null)
```

##  Usage Example

```kotlin
PlayerScreen(MediaFilesBuilder.playlist(), viewModel { PlayerViewModel(application) },
                                    playerViewConfiguration = PlayerViewConfiguration(
                                        features = PlayerFeatureConfiguration(
                                            mediaInfos = PlayerFeatureMediaInfos(
                                                autoplay = true,
                                                shuffle = true,
                                                title = true,
                                                description = true,
                                                chapters = true,
                                                enabled = true
                                            )
                                        ),
                                        controllerConfiguration = PlayerControllerConfiguration(
                                            zoomInPortrait = false,
                                            zoomInLandscape = true,
                                            topConfiguration = PlayerViewTopConfiguration(
                                                showTitleInPortrait = false,
                                                showTitleInLandscape = true),
                                            bottomConfiguration = PlayerViewBottomConfiguration(false),
                                            centerConfiguration = PlayerViewCenterConfiguration(
                                                showPlayPauseButton = true,
                                                showPreviousButton = true,
                                                showFastReplay = false,
                                                showNextButton = true,
                                                showFastForward = false
                                            ),
                                            enabled = true
                                        ),

                                        animation = PlayerViewAnimation()
                                    )
                                )

```

Alternatively, use PlayerViewModel directly and build your own UI around it.

##  Configuration

###  Theming 

If you're using the bundled PlayerTheme, colors can be customized via your colors.xml:

```xml
<resources>
    <color name="primary">#FFFF0000</color>
    <color name="secondary_light">@android:color/white</color>
    <color name="secondary">@android:color/white</color>
    <color name="secondary_dark">#FF282828</color>
</resources>
 ```

###  Player Behaviour 
The PlayerViewConfiguration class allows you to control player features, layout behavior, and animations via Compose parameters.
  
##  Security Notes
LumiPlayer focuses purely on UI and playback. For remote media playback in production, consider:

• Adding a network_security_config.xml

• Enforcing HTTPS traffic

• Using file URI sanitization for untrusted media

##   Screenshots



##   Development Notes
Requirements
• Min SDK: 21+

• Target SDK: 35

• Java: 17+

• Gradle: 8.9+

##   Why I Built This
LumiPlayer was created as a hands-on project to apply my knowledge of modern Android development, architecture patterns, and Compose-based UI design. It was also a way to experiment with modular publishing and player customization at scale. It was made mainly for fun. 

##  Author
@mamila — open to feedback, collaboration, or a chat over coffee.

##  License
Apache License 2.0 — free to use, modify, or integrate into your own projects.

