flowchart TD
    A[User Request] --> B[urls.py]
    B --> C[views.py]
    C --> D[models.py]
    C --> E[templates/]
    D --> F[(Database)]
    E --> G[Response to User]
    C -->|Admin| H[admin.py]
    D --> I[migrations/]
