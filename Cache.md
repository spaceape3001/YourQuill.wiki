*Your Quill* employs a temporary SQLite database as a cache, consider data in here as disposable.  Each invocation of the server will destroy any existing cache and rebuild it.

*Performance tip: Place this database onto a RAM disk for maximum performance.*