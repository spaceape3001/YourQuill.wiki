Most of the file formats will be leverage the standard file defined in the source code.  This is so the format is consistent to the end user for easy manipulation in their favorite text editor.  It's pretty straight forward, a list of attributes followed by the content.  In some files, the content is held to "nothing" and is simply using the attributes.

````
# Comment
...attributes...

...content....
````

Note, the separator between attributes and contents is a blank line.  Now, attributes have the general syntax of:
````
cmd [id] key value
````
"cmd" is optional and starts with punctuation, with exception of '%' which is reserved for the key.
"[id]" is optional and denotes a user-defined ID for later reference, the ID can any combination of letters, numbers, punctuation, until it encounters that "]".  
"key" is required, starts with '%' or a letter or a number, continues with any punctuation, letters, or numbers, until it hits a space.
"value" is the value of the attribute, it starts with the first non-space after the key to the end of the line.  A single set of double quotes will be removed around the attribute.

Attributes can typically nest, an increase of whitespace will indicate this.  However, some formats may have this feature disabled, in which case, the attributes would all be considered top-level.
