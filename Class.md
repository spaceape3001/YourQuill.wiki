Class, short for classification, is the general type for an atom.  It's used to bind similar atoms together, make them searchable, and is used in the auto-deduction for edges.  

**Note: beware of the C++ idiom here, ``class`` is a reserved C++ keyword, and ``Class`` causes issues in Qt's MOC if ``#include <db/atomsys.hpp>`` occurs BEFORE the include for the qobject derived class.**

Derivation, the process of specialization, is supported.  For instance, a "character" class can derive from an "entity" class, where an entity can be an actor to an event class.

Class definition files ``*.cls`` are contained in the ``.classes`` folder.  Examples can be found in the plot template in the share directory.  These files list the properties of the class, and the predefined fields that are typically found/used on atoms of the class.

````
%      Character
is     Entity
plural Characters
field  Name
````

### Edges

Edges are atoms that point from one atom to another, and can thus be declared in the class file.
````
%       Kin
source  Character
target  Character
reverse Kin
field   role
````
Where the kin represents an edge that points from one character to another, and a reverse-kin relation can be typically be had.  (ie, sibling <=> sibling)

#### Reverse Specifier

This specifies the types of edges that typically *reverses* the association being made.  ie, parent <=> child.

#### Source Specifier

This specifies what types of atoms the edge is pointing *from*.  

#### Target Specifier

This specifies what types of atoms the edge is pointing *to*.

### Fusion

Fusion of class definitions will aggregate the fields/source/derivations.  Name/plural attributes to a class definition are overridden depending on the order of the roots.

### Folder

ALL class definitions will reside in the ``.classes`` folder in the workspace.  All other folders will be ignored for this purpose.

### Keys

Class keys are the portion of the filename within the .classes folder.   So, ``Character.cls`` has a key of ``character``.  (Note, keys are case insensitive.)

### Icons

(technically todo outside of server-startup)

Icons are stored in the ``.classes`` folder as ``${key}.${ext}`` where ``${key}`` is the class key and ``${ext}`` is the image format file extension.  SVG is preferred for scalability.

### Use/Is

The ``is`` in the example defines a relation where an atom of the derived class automatically is and fulfills the role of the base class.  Rules in this case.

1.  ``is`` automatically chain, so a Character is derived from Entity which, in turn, is also an Named atom.
2.  ``source`` will automatically import ***EXCEPT*** when source specifiers are given.
3.  ``target`` will automatically import ***EXCEPT*** when target specifiers are given.
4.  ``reverse`` will automatically import ***EXCEPT*** when reverse specifiers are given.
5.  fields will automatically import

