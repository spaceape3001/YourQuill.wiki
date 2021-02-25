The workspace is a project, it's where one does their work.  A workspace is defined by the quill configuration file ``.yquill`` and will consist of one or more roots.  Currently, roots are directories, however, this will be eventually extended to include zipped bundles of files.

**Note:** Quill files are typically read once on startup, therefore, the data kept in them is to be minimal.

Parts of a quill file:
* ***Abbreviation*** &mdash; A very short bit of text for the project name.  (ie, "HP" for Harry Potter)
* ***Author*** &mdash; Author of the project/workspace
* ***Auxiliary Port*** &mdash; Auxiliary port number that an equivalent server could be running at.
* ***Cache*** &mdash; Location of the cache Sqlite database, defaults to ``cache`` in temp.
* ***Copyright*** &mdash; Asserts a copyright with the relevant text
* ***Disclaimer*** &mdash; Denies a copyright with the relevant text (ie, it's fanfiction)
* ***Home*** &mdash; Home URL (TBD)
* ***Ini*** &mdash; Location of the temporary server INI file needed, defaults to ``ini``in temp.
* ***Local User*** &mdash; This will be the user-of-record when changes are submitted locally
* ***Log Dir*** &mdash; This is the location of the log directory, defaults to ``logs`` in temp.
* ***Name*** &mdash; NAME of the project/workspace
* ***Port*** &mdash; Port number for the server to be running on [0-65535], zero will use the hard-coded default of 25505.  Different port numbers are recommended when having multiple workspaces on a computer.
* ***Read Timeout*** &mdash; Server setting on when to shut off an over-active client.
* ***Root*** &mdash; Directories/zips that are considered part of this project/workspace
* ***Temp Directory*** &mdash; Directory for temporary runtime files, including logs, defaults to $tmpdir/yquill/$quill-dir-name
* ***Templates*** &mdash; Directories/zips that are prepackaged with ***Your Quill*** or common user-defined source.
