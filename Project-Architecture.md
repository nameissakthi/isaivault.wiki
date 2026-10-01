# Project Architecture

IsaiVault follows a client-to-cloud architecture. There is no server in here. The IsaiVault Application will act as a top layer/facade.

The React Native application communicates directly with Google services to authenticate users and access their music files.

### Architecture Overview

```mermaid
flowchart TD
    A[IsaiVault Mobile App]
    B[Google OAuth 2.0]
    C[Google Drive API]
    D[User Music Files]

    A --> B
    A --> C
    C --> D
```

### Main Components

* **Google OAuth 2.0:** Provides Google account authentication and authorization.
* **Google Drive API:** Allows the application to access music files stored in Google Drive.
