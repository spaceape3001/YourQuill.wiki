Roots are where keys in the graph database begin.  These are normally directories/folders on the filesystem, however, there is a desire to also support ZIP file (or other container formats).  For roots of operational projects, it'll contain a ``.yquill`` [***Workspace***](Workspace) file.

### Hidden files

Hidden files that start with a "." are reserved for configuration/quill use.  Common hidden files/folders include:

* ``.background.jpg`` &mdash; One of the options for a default web background
* ``.background.png`` &mdash; One of the options for a default web background
* ``.background.svg`` &mdash; One of the options for a default web background
* ``.classes`` &mdash; Atom classes configuration folder
* ``.config`` &mdash; General configuration folder
* ``.css`` &mdash; CSS file for the web aspect
* ``.footer`` &mdash; Footer to every web page
* ``.git`` &mdash; Optional source control for those using GIT (not yet integrated)
* ``.summary`` &mdash; Project summary for the default home page
* ``.svn`` &mdash; Optional source control for those using SVN (not yet integrated)
* ``.tags``` &mdash; Tags configuration folder
* ``.yquill`` &mdash; Quill project configuration file
* ``*/.folder`` &mdash; Folder configuration file, within the root structure.
