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

### Fusion

Fusion of class definitions will aggregate the fields/source/derivations.  Name/plural attributes to a class definition are overridden depending on the order of the roots.

### Folder

ALL class definitions will reside in the ``.classes`` folder in the workspace.  All other folders will be ignored for this purpose.

### Keys

Class keys are the portion of the filename within the .classes folder.   So, ``Character.cls`` has a key of ``character``.  (Note, keys are case insensitive.)

### Icons

(technically todo)

Icons are stored in the ``.classes`` folder as ``${key}.svg``, ``${key}.png``, ``${key}.gif``, ``${key}.jpg``.  SVG are preferred for scalability.

