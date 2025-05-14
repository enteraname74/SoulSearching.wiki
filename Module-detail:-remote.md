This module contains all elements related to remote calls (specific data sources, http client).

For now, it is used to retrieve the following remote elements:
- **lyrics** from the `lrclib.net` service
- **latest release** of the app from the GitHub API.

**Ktor** is used to handle HTTP requests. A custom client is built for Android and Desktop, incorporating custom serialization (see [[Module detail: serialization|Module detail: serialization]]).