Here are some key details about the project:

- **Storage Properties**: The project uses a `persistence/src/main/resources/storage.properties` file to determine the storage path. You can customize this path by editing the properties file.

- **Storage Definition**: The `StorageDefinitionManager` interface and the `SingleFileStorageDefinitionManager` class in the `persistence` module define how storage is created, deleted, and retrieved.

- **Storage Manipulation**: The `StorageManipulationManager` interface and the `SingleFileStorageManipulationManager` class in the `persistence` module handle file manipulation operations such as adding, retrieving, updating, and deleting files within the storage.
