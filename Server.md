The server is central to the cohesion desired in this package.  It's got two primary roles:
1) Maintains the cache
2) Be a web server for *light* processing tasks.

While there were plans to make these into separate executables, the logistics of coordination meant it was easier to combine the two.