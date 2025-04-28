This module contains the desktop application. It holds a single function, used to instantiate the desktop app. 

## Instantiation of the desktop app 
The `main()` function contains the koin definition and some desktop related logic, like some code to handle screen resize and minimize/maximize logic :
```kt
val windowState = rememberWindowState(
    size = DpSize(
        width = settings.get(SoulSearchingSettingsKeys.Desktop.WINDOW_WIDTH).dp,
        height = settings.get(SoulSearchingSettingsKeys.Desktop.WINDOW_HEIGHT).dp
                + Toolkit.getDefaultToolkit().getScreenInsets(Frame().graphicsConfiguration).top.dp,
    ),
    placement = if (settings.get(SoulSearchingSettingsKeys.Desktop.IS_FULLSCREEN)) {
        WindowPlacement.Fullscreen
    } else {
                WindowPlacement.Floating
    },
)
```

All the app is contained in the `SoulSearchingDesktop()` function, from the [[shared-ui|Module detail: shared-ui]] module.

## Building an executable
For now, Soul Searching on desktop is only entirely supported with **flatpak**. Because I'm only able to build for Linux distribution, I choose the flatpak format, as it let me bundle the app with some needed dependencies.

### Building the flatpak release
You can use the following command to build the flatpak version of the app:
```
./gradlew desktopApp:packageFlatpakReleaseDistributable
```

