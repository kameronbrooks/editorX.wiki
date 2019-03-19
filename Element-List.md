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

This markup will represent a list of Vector3 objects, Each list item will show "Vector Data:" and then 3 float fields (to access each x,y and z fields of the vector)

**Fields/Properties**

For each child element of the listitem element, editorX will try to find a member of the class that has that name. In the example above, the floatfield named `x` will correspond to the `x` property in the Vector3 class. 

**Methods**

If the child element is a button type, the name will correspond to a Method of the class. For Example if we add a button to the above class:

```xml
<list type="UnityEngine.Vector3" count="10">
   <listitem>
      Vector Data:
      <floatfield name="x" />
      <floatfield name="y" />
      <floatfield name="z" />
      <textbutton name="Normalize" value="Normalize Me Captain!" />
   </listitem>
</list>
```

Clicking this button will call the `Normalize` Method on the instance of the Vector3 that that item represents.

These elements can access, _public and private members_ on the target class. 

- - -

**Unique Attributes**

* type
   * _(string)_ The name of the datatype that the listitem elements represent

