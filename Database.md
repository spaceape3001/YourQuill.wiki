The "database" in the YourQuill is the collection of files, in one or more root directories, the comprise the actual information in the user's project.  This should *NOT* be confused with the cache.  This database is designed as a graph of interrelated atoms, objects that have attributes, may optionally point between atoms.

Formally, a graph is a collection of nodes and edges, and YourQuill makes a database out of it.  

For example, if Ron and Harry were to play a pickup game of Quidditch at the Burrow:
[[https://raw.githubusercontent.com/spaceape3001/YourQuill/master/docs/diagrams/atom-node-edge-potter.png]]

Harry, Ron, and the Burrow are represented by atoms, nodes that are points of information.  However, the game itself is another node, because it's an event that happens at a fixed point in space and time in the context of a story.  Connections between the four objects are edges, also considered atoms, and they bind this data together.  It's the analysis of these nodes and edges to deduce more connections, that's been the power of the previous iterations of this software; specify a character's parents was sufficient to deduce children, siblings, and produce a clickable family tree.  As data is fed into the database, it's web and power will grow.

