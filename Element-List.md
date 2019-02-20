## List & ListItem

### List
The list element will display a vertical list of elements. The elements that are shown are created using the child listitem element as a template. A list should only have one child, and that child must be a listitem element.
Another constraint is that listitems only can exist as a child of a list.

### ListItem
A listitem element represents one element of the array in the parent list. The listitem element corresponds to the type specified by the parent list element, and therefore can represent fields, properties and methods of an object using child elements of the listitem. The listitem serves as a template for displaying and manipulating the members of an object, the list item is the "view" for a given object type.




**Example**

```xml
<list>
   <listitem>
   </listitem>
</list>
```

To access members of the target object, name the children of a listitem the same as the field or prorperty that you want to represent:

**Example**

```xml
<list type="UnityEngine.Vector3" count="10">
   <listitem>
      Vector Data:
      <floatfield name="x" />
      <floatfield name="y" />
      <floatfield name="z" />
   </listitem>
</list>
```

This markup will create a list of 10 Vector3 objects, Each list item will show "Vector Data:" and then 3 float fields (to access each x,y and z fields of the vector)

- - -

**Unique Attributes**

* type
   * _(string)_ The name of the datatype that the listitem elements represent
* count
   * _(int)_ The size of the array
