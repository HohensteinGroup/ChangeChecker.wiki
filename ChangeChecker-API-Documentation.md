# ChangeChecker API Documentation

This document descripes the "ChangeChecker" API in more detail including limitations and edge cases.

From now on I distinguish between three differente data structures:
* arrays 
* objects
* "value likes" (Objects who behave like values e.g. [decimal.js](https://github.com/MikeMcl/decimal.js/))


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

This method transforms the incoming data to the following three structures:
* ObjectDiff
  * PropertyDiff
* ArrayDiff


### ObjectDiff
#### $isDeleted
The flag is set to true, if the object is present in the snapshot but not in the model.
#### $isCreated
The flag is set to true, if the object is not present in the snapshot but in the model.
#### $isChanged
This flag is set to true, if any properties **value** or **reference** has changed.

### PropertyDiff
#### $isCreated
The flag is set to true, if the **value**, **"value like"** or **reference** of the property has changed.
#### $formerValue
This is the former value, "value like" or reference. If the property referenced an object in the snapshot $formerValue is bound to the related ObjectDiff.
#### $value
This is the present value, "value like" or reference. If the property referenced an object in the snapshot $formerValue is bound to the related ObjectDiff

### ArrayDiff
#### $deleted
This property contains all deleted values, "value likes" and the diffs of the deleted objects or arrays.
#### $inserted
This property contains all inserted values, "value likes" and the diffs of the deleted objects or arrays.
#### $other
This property contains all values, "value likes" and the diffs of the objects and arrays not in $deleted and $inserted.
#### $isDeleted
The flag is set to true, if the array is present int the snapshot but not in the model.
#### $isCreated
The flag is set to true, if the array is not present in the snapshot but in the model.
#### $isChanged
This flag is set to true, $deleted or $inserted contains any entry.
