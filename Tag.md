A tag is a way to group or mark things in the graph for a generic purpose.  For instance, a tag could mark things involved in a particular story, or campaign.

### Tag Configuration File

The tag configuration is a simple [StdFile](StdFile) that declares it.  

For example ```fancy.tag```:
````%  Fancy
desc  This is a fancy tag, tracking fancy stuff.
note  Note to self....
leaf  all-fancy
````

All these attributes are optional, they are interpreted as:
* ***``&``*** &mdash; The title/name of the tag (capitalization, spaces, etc)
* ***``desc``*** &mdash; Brief description for the tag
* ***``note``*** &mdash; User-defined notes about the tag
* ***``leaf``*** &mdash; A leaf that summarizes this tag (ie, location)


### Folder

Tags are declared in the .tags folder.  Tag documents found outside this folder are ignored.

### Keys

The key for a tag is taken as the filename portion before the ".tag" in the definition file.

### Icons

(todo...technically) 

Icons are stored in the .tags folder, as tag.svg, tag.png, tag.gif, or tag.jpg.  SVG is recommended.



