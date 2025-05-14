The main part of the application. It contains the **model** of the app, its **use cases**, **repositories interface** and other utils.

## Model
The `model` folder contains all the main classes of the app, used in other modules. From business model classes (`Album`, `Artist`, `Music`, ...) to other useful classes (`SoulSearchingSettings`, `CoverFolderRetriever`, ...). I will go into the details of some of these classes.

### SoulSearchingSettings
Soul Searching uses an SQL database to store its main data (albums, artists...). However, for small data (selected color theme, shown elements on the main screen, permissions state...), the choice has been made to use a key-value system. `SoulSearchingSettings` is an interface that provide support for reading/editing key-value pairs. The implementation of it is done in the `app` module.

The `SoulSearchingSettingsKeys` object contains all the keys (with their default value) used in the app.

### SettingsFlowSystem
The `SettingsFlowSystem` object is used to handle the access of key-value elements as flows. With it, we can automatically be updated when the value of a key changes with the following method, in the `SoulSearchingSettings` interface: 
```kt
fun <T> getFlowOn(settingElement: SoulSearchingSettingElement<T>): Flow<T>
```

## Use Case
The app principally utilizes use cases to handle business work. Each business elements of the app possess some use cases. There are some common use case (`CommonAlbumUseCase` for example) that handle multiple small and simple actions (generally, actions that require only on one repository, the one linked to the same business part of the use case). For other, more complex, use case, they exist in their proper files (`DeleteArtistUseCase` for example).

## Util
### LocalDatabaseVersion
This object stores the current local database version of the app. It is defined in the `domain` module, as it is used in the `app` module (for checking if we should show the app migration screen) and the database modules.
