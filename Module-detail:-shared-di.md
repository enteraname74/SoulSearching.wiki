The module that contains all the dependency injection logic and provides a global DI module for the app to abstract all the other module's DI modules.

It contains a way for the `app` module to include all the other modules DI logic without the need to depend on these modules. The `app` module will thus just need to have a dependency on this `shared-di` module. It's a way to abstract how the app is working (with repositories, datasources, dao...etc.) from the UI perspective.

The app will have access to a main module, containing all the dependency logic of the other modules: 
```kt
val mainModule = module {
    includes(
        localModule,
        remoteModule,
        repositoryModule,
        domainModule,
        playbackModule,
        fileManagerModule,
        musicManagerModule,
    )
}
```