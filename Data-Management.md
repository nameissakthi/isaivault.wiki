# Data Management

IsaiVault does not currently use a dedicated backend database.

Application-related information is maintained locally on the user's device and synchronized with Google Drive to keep the data updated and accessible.

### Music Storage

Actual music files are stored in Google Drive. The application accesses these files through the Google Drive API.

### Folder Structure

During the initial setup, users are required to select two folders from their Google Drive:

* **Root Folder:** Stores IsaiVault application data, such as playlists, favourites, and other metadata.
* **Music Folder:** Contains the user's music files that IsaiVault can access and play.

### Folder Alignment

The following diagram illustrates how IsaiVault organizes its data in Google Drive.

```mermaid
flowchart TD
    A[IsaiVault Mobile App]

    A --> B[Root Folder]
    A --> C[Music Folder]

    B --> D[Application Data]
    D --> E[Playlists]
    D --> F[Favourites]
    D --> G[Other Metadata]

    C --> H[User Music Files]
```

### Data Synchronization

* Application data is maintained locally for quick access.
* Changes to application data are synchronized with the Root Folder in Google Drive.
* Music files remain in the Music Folder and are accessed when required.
* The application uses Google Drive as the cloud storage location for both application data and music files.
