# Configuration via local_settings.py

TubeSync uses a tiered settings system to separate **user-adjustable preferences** from values needed for **system stability**.

## Persistent Configuration (Docker)
For users running TubeSync in **Docker**, the primary way to customize your installation is through the `/config` volume mount. 

The application is configured to look for your overrides at:
`/config/tubesync/local_settings.py`

Settings defined in this file are **automatically preserved** across container updates, recreations, and image pulls.

### Why two different settings?
TubeSync distinguishes between the **functional default** and the **migration default**:

1. **`MEDIA_FORMATSTR`**: Your adjustable override. The `AddSourceView` and `SourceForm` prioritize this value, ensuring the UI reflects your custom preferences.
2. **`MEDIA_FORMATSTR_DEFAULT`**: A hardcoded constant in the `Source` model definition. **Do not modify this** in the core `settings.py`, as doing so will trigger a Django database migration.

### Managing Media Formats
To enforce a global naming convention for all new sources (and as a fallback if a source's format is cleared), use the `MEDIA_FORMATSTR` setting.

#### Example Configuration
Add (or create) this in your `/config/tubesync/local_settings.py`:

```python
# Custom global naming convention
# This is injected into the UI and used as a fallback if the field is cleared.
MEDIA_FORMATSTR = '{yyyy_0mm_dd} - [{key}] - {title}.{ext}'
```

### The Startup Process
Because TubeSync uses a specialized startup routine, your changes are applied before the web server begins processing requests:

1. **Automatic Persistence:** On container start, the `tubesync-init` script checks for the existence of `/config/tubesync/local_settings.py`.
2. **Startup Logs:** You can verify that your custom settings were detected and applied by checking the container logs. The `tubesync-init` script will log the copy or sync of this file during the initialization phase.
3. **Precedence:** If this file exists in the `/config` mount, its values (like `MEDIA_FORMATSTR`) will overwrite any defaults.

### Validation Logic
When you save a `Source` via the Web UI:
* **New Sources:** The `AddSourceView` pre-populates the field with your `MEDIA_FORMATSTR`.
* **Existing Sources:** Editing a source preserves its **previously saved** format.
* **Fallback:** If the `media_format` field is cleared or contains only whitespace, the system silently restores it to `MEDIA_FORMATSTR` (or the migration default if no local setting exists).

This ensures the `Source` record always contains a valid format string before it is committed to the database.
