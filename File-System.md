Files, obviously, form the basis for the graph database.  Some distinctions are needed though, especially between the physical filesystem of the drive and the logical system presented to the user.  

##  Physical Filesystem

[***Roots***](Root) form the basis of the keys, of the graph database.

***Directory*** is a directory on the drive, it can be in the top-level root, or a sub-directory.  

***Fragment*** is the individual file on the drive.  A fragment's parent is always a directory.

Paths of the files/directories from the root directory form the basis for the key that's used in the logical filesystem.

## Logical Filesystem

Logical is the aggregation, the fusion of all the roots, into a single case INSENSITIVE file structure.  This aggregation is  done by the scanner portion of the server.

***Folder*** is a logical directory, formed by one or more directories with the same key, that contains a collection of documents and sub-folders.  I

***Document*** is a logical file, formed by one or more fragments.

