Handles the **fetching of musics** on a device. It also contains the logic for handling **multiple artists**.

## Fetching musics from the user device
The `MusicFetcher` abstract class handles the fetching of music files from the user device. Android and Desktop have their own implementation to better handle the metadata extraction of music files.
This class is used to do the initial fetch of music files on the first launch of the app and others fetch with a list of hidden folders and already saved music paths.

When fetching music files, the related elements (album, artist, ...) are also built. Data are cached before being batched upserted in the database. This is done to improve the performance of SQL operations. The `OptimizedCachedData` data class is used to save these data. The `MusicPersistence` then uses it to save the cached data to the database. Cached data can be preloaded from the database. This is useful to avoid recreating already existing data when doing music fetch after the first app launch fetch.

## Handling multiple artists
One music can be linked to multiple artists, depending on the content of the music file's metadata. Depending on where the check for multiple artist is done, we need to use/update specific data. The `MultipleArtistManager` abstract class handles this work. Multiple implementation of it are made to work with different data.

### RepositoryMultipleArtistManagerImpl
This implementation is used to simply check for multiple artists in the settings of the app. The source of data is the local database.

### FetchAllMultipleArtistManagerImpl
This implementation is used when checking for multiple artists during the initial music fetch of the first app launch. The source of data is entirely cached data.

### AddNewSongsMultipleArtistManagerImpl
This implementation is used when checking for multiple artists during a fetch of music from the settings of the app. This implementation is based on the `FetchAllMultipleArtistManagerImpl` implementation, as it uses cached data (newly fetched songs) and the local database (for comparing with the existing songs).
