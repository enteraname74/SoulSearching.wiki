In this Page, I will explain how the project is structured.

## General structure
Soul Searching is divided in multiple **modules** and follows the **Clean Architecture** pattern.

## Modules
### core-ui
This module contains reusable UI components (more globally, the **design system** of the app) and UI/UX utils (loading manager, color theme manager,...).\
More detailed information here: [[core-ui|Module detail: core-ui]]

### desktopApp
The module containing the desktop application. It's a simple module with only a main function used as the entry point of the desktop app. It also contains logic for building the desktop app (notably, the **flaptak** one).\
More detailed information here: [[desktopApp|Module detail: desktopApp]]

### domain
The main part of the application. It contains the **model** of the app, its **use cases**, **repositories interface** and other utils.\
More detailed information here: [[domain|Module detail: domain]]

### features
This folder contains multiple modules. Each of these modules contain logic for a specific subject that needs specific dependencies and/or that are reused throughout the app.

#### 1. filemanager
Used for updating the **metadata** of a music file and managing the file **covers** of the app.\
More detailed information here: [[filemanager|Module detail: filemanager]]

#### 2. musicmanager
Handles the **fetching of musics** on a device. It also contains the logic for handling **multiple artists**.\
More detailed information here: [[musicmanager|Module detail: musicmanager]]

#### 3. playback
This module contains all the **playback logic** (player, notification,...).\
More detailed information here: [[playback|Module detail: playback]]

#### 4. serialization
**Serialization logic** for each platform.\
More detailed information here: [[serialization|Module detail: serialization]]

### local-android
**Local database** implementation for **Android** (**DAOs**, entities, **data source implementation**...).\
More detailed information here: [[local-android|Module detail: local-android]]

### local-desktop
**Local database** implementation for **desktop** (**DAOs**, entities, **data source implementation**...).\
More detailed information here: [[local-desktop|Module detail: local-desktop]]

### remote
Contains all elements related to **remote calls** (specific data sources, **http client**).\
More detailed information here: [[remote|Module detail: remote]]

### repository
This module holds the implementation of the **repositories**, and the interface of the **data sources**\
More detailed information here: [[repository|Module detail: repository]]

### shared-di
The module that contains all the **dependency injection** logic and provides a global **DI module** for the app to abstract all the other module's DI modules.\
More detailed information here: [[shared-di|Module detail: shared-di]]

### shared-ui
All the app is in this module (views, UI logic,...). The Android entry point is also in this module.\
More detailed information here: [[shared-ui|Module detail: shared-ui]]