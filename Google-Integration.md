# Google Integration

IsaiVault uses Google OAuth 2.0 for authentication and the Google Drive API to access files stored in the user's Google Drive.

Both integrations are handled directly by the React Native application without requiring a dedicated backend.

### Authentication

* Users connect their Google account to IsaiVault.
* Google OAuth 2.0 handles authentication and authorization.

### Google Drive Integration

* The application uses the Google Drive API to access the user's files.
* Every data will be sync with the Google Drive with the help of the API.

### Integration Flow

```mermaid
flowchart TD
    A[IsaiVault Mobile App]
    B[Google OAuth 2.0]
    C[Google Drive API]
    D[For Auth]
    E[For Music Data]

    A --> B
    A --> C
    B --> D
    C --> E
```

### References

- [Google OAuth 2.0 Documentation](https://developers.google.com/identity/protocols/oauth2)
- [Google Drive API Documentation](https://developers.google.com/workspace/drive/api/guides/about-sdk)