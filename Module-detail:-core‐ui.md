This module contains the **design-system** of the app and UI reusable elements.

## Design system
Core UI components of the app are generally prefixed by the `Soul` keyword (`SoulButton`, `SoulDialog`, ...). Also, the `UiConstants` object contains all UI constants used in the app like spacing or typography for example.\
I will not cover the basic components like buttons or dialogs here. Instead, we will look at some specific components.

## Feedback manager
The `FeedbackPopUpManager` handles the `FeedbackPopUpScaffold` and is used to give the user feedback about an action. For example, the Easter egg in the app uses it. There are two implementation of it, one for Android (with a Toast) and one for Desktop (with a Snackbar).

## Adaptive lists
Soul Searching uses custom list components. These custom lists are used to add a scroll bar on desktop devices. Thus, instead of using a `LazyColum`, one should use a `LazyColumnCompat`. It goes the same for most of the other kind of lazy lists.

## Loading manager
The `LoadingManager` handles the `LoadingScaffold` used to block the user's screen and show a loading indicator. It is used when doing work that can take some time (updating an album, deleting an artist...).

## Multi selection
The `MultiSelectionManager` handles the `MultiSelectionScaffold`, giving an interface when the user is in a multi selection mode.

## Strings
Instead of using XML for the strings format, Soul Searching uses a custom implementation with Kotlin. This system was made back when no support for XML strings existed for multiplatform project. 

> Eventually, the current system should be migrated to the recently added XML strings support for multiplatform project.

### Adding a string entry to the project
Opens the `strings.kt` file and add a variable in the `Strings` interface. Implement this variable in the elements that implement this interface (`FrStrings` and `EnStrings`). 

### Using a string in the project
You can use a string by using the global `strings` variable:
```kt
import com.github.enteraname74.soulsearching.coreui.strings.strings

val string: String = strings.mySuperString
```
## Text fields
Text fields are heavily customized in Soul Searching. The primary way of using them is from a view model, to better handle forms (see `SoulTextFieldHolderImpl` or `SoulDropdownTextFieldHolderImpl` for view model use).

### Color theme
#### Dynamic theme
Soul Searching has a system for dynamic color theme, depending on covers (music cover, playlist cover...). The `DynamicColorThemeBuilder` object is used to create a dynamic theme.\

#### Accessing the current theme
You can use the following code to access the current theme of the application:
```kt
import com.github.enteraname74.soulsearching.coreui.theme.color.SoulSearchingColorTheme

val primaryColor: Color = SoulSearchingColorTheme.colorScheme.primary
```
### Window size
To handle multiple size, Soul Searching uses a system of width Threshold to handle UI differently depending on the size of the screen.
Example:
```kt
import com.github.enteraname74.soulsearching.coreui.utils.WindowSize
import com.github.enteraname74.soulsearching.coreui.utils.rememberWindowSize

val windowSize = rememberWindowSize()
when (windowSize) {
    WindowSize.Small -> {
        /* UI logic for small screens
    }
    WindowSize.Medium -> {
        /* UI logic for medium screens
    }
    WindowSize.Large -> {
        /* UI logic for large screens
    }
}
```

Other helper function can help you build adaptive layouts:
```kt
@Composable
fun rememberWindowHeight(): Float
@Composable
fun rememberWindowWidth(): Float
@Composable
fun rememberWindowHeightDp(): Dp
@Composable
fun rememberWindowWidthDp(): Dp
@Composable
fun getNavigationBarPadding(): Int
@Composable
fun getStatusBarPadding(): Int
```
