The server is central to the cohesion desired in this package.  It's got two primary roles:
1) Maintains the [cache](Cache)
2) Be a web server for *light* processing tasks.

While there were plans to make these into separate executables, the logistics of coordination meant it was easier to combine the two.

## File Scanning

File scanning is done by a dedicated thread.  It continually scans the roots of the projects, directly maintains the File System tables in the cache, and will call registered handlers when changes are detected in files.  The scanning code in the ``yScanner.hpp`` and ``yScanner.cpp`` C++ files in the server executable.

## Cache Maintenance

Creating and maintaining most of the cache is the responsibility of the registered "importers" within the server application.  This code is migrating into ``yUpdater.cpp`` and the corresponding files starting with ``u(whatever).cpp`` within the server application

## Web Server

Web server pages generally reside in files that start with ``p(whatever)``.cpp
