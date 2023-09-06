Here are some key details about the project:

- **Storage Properties**: The project uses a `persistence/src/main/resources/storage.properties` file to determine the storage properties. Right now it has values for the storage path. It also contains path values for temp and backup files used during data deletion. You can customize these paths by editing the properties file.

- **Storage Definition**: The `StorageDefinitionManager` interface and the `SingleFileStorageDefinitionManager` class in the `persistence` module define how storage is created, deleted, and retrieved.

- **Storage Manipulation**: The `StorageManipulationManager` interface and the `SingleFileStorageManipulationManager` class in the `persistence` module handle file manipulation operations such as adding, retrieving, updating, and deleting files within the storage.

- **Result** & **ResultDTO**: These classes are used to return the result of the operation. ResultDTO extends Result. Result contains error message while the ResultDTO also may contain an object that should be returned by that operation (e.g. getStorage method return a File object pointing to the storage.)