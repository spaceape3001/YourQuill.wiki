A leaf is a page, with attributes, in the wiki (stored as ``*.y`` file extension).  A class-declaration will create an atom.  

The leaf file has the [StdFile](StdFile) format.  Attributes that start with '%' are considered system attributes, defined to have special meanings in the software.  At least one attribute is expected, that's the '%' for the title.

For example,

````% Firebolt
%is Vehicle

The Firebolt is ...
````

### System attributes

* ``%`` &mdash; Title for the page
* ``%abbr`` &mdash; Declares the common abbreviation for the atom
* ``%desc`` &mdash; Brief description
* ``%format`` &mdash; defines the format of the text, defaults to markdown.  Current supported options are ``Markdown``, ``ASCII``, ``Plain``, ``Html``, where ascii &amp; plain are both simple, preformatted text.
* ``%is`` &mdash; Declares the applicable atom classifications (ie, character, club, school, etc) 
* ``%notes`` &mdash; User defined notes, not included in the wiki.  (ie, "This is the real villian.")
* ``%tag`` or ``%tags`` &mdash; Tags for the atom

### Classification

The ``%is`` (or one of its several variations) is a comma separated list of atom classes (use their keys).  

.... more todo ....



