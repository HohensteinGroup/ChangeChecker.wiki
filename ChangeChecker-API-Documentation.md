# ChangeChecker API Documentation

This document descripes the "ChangeChecker" API in more detail including limitations and edge cases.

## takeSnapshot

This method simply builds up a clone by recursing through the input object while maintaining a map of previously visited references in order to avoid infinitely traversing cycles.
* Function, set only and "__" (double underscore) prefixed properties get ignored.
* Get only properties will be transformed to non writable properties.
* The prototype chain does get walked but not duplicated (the clone owns all properties).
* If a plugin matches for any node of the incoming object (via "isMatch") the provided "clone" method gets called to obtain the copy.
_This is where you start if parts of your model contains logic which should not stripped out or the prototype is importent._

**Important note:**
The input object and all childs will be associated with an unique "objectId" using symbols ([MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol))! This is how "createDiff" will match the corresponding objects later on.

## createDiff
_If you think about the diff you must think about memory, references and values._

This method creates the diff which contains this three structures:
* ObjectDiff
   * PropertyDiff
* ArrayDiff

### ObjectDiff
#### $isDeleted
This method visits all objects of the snapshot and the present model. If an object is not referenced by any other object it gets marked as deleted. 
This means you can delete an object from an array, but $isDeleted is still false, if the object is referenced by another object as well.

#### $isChanged
This flag is set to true, if any properties **value** or **reference** has changed.

#### $isChanged
The $isCreated flag should be clear: The object must not be present in the snapshot.