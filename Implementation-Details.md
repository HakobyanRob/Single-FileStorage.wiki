### How the Single-FileSystem Works

### Add File
When adding a file to the storage, the file's contents are encoded in Base64 format. This approach ensures that both binary data and text in multiple languages and character sets are safely stored within the storage. Alongside the encoded content, metadata such as the filename and the length of the Base64-encoded data are stored. This metadata simplifies future retrieval and ensures that each file is uniquely identifiable within the storage.

Example:
- File Name: `text.txt`
- File Content: `helloWorld`

Stored Data: `25|text.txt|aGVsbG9Xb3JsZA==`

### Get File
This method is given a file name to find the file in the storage. The storage is traversed over effectively using the already known lengths of the files making it easy to avoid name collisions and faster than reading each byte separately.
A byte[] is returned to the user who can specify a file path and a new file name for the retrieved file. The user can also skip this and the file will be created with the original name in the current directory.

### Delete File
Works similar to ```Get File``` to find the file to remove from the storage. It copies all the data that should be kept into a temporary file. After traversing the whole file it replaces itself with the temporary file. It ensures data corruption will not happen by using a backup file to fall back to in case of any exceptions. 

### Update File
This method is a combination of ```Delete File``` and ```Add File``` methods.

### Exceptions
All the exceptions are handled and instead Result objects are returned describing the results of the operation.
### Multithreading 
Multithreading is handled using read and write locks which make sure that multiple reads can happen at the same time, but writes have exclusive access to the storage.