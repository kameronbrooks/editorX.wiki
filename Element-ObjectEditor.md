## ObjectEditor

The object field allows for any UnityEngine.Object value. This element will show the inspector editor for the object in the window.


**Example**

```xml
<objecteditor></objecteditor>

<objecteditor/>
```

- - -

**Unique Attributes**

* value (or "path")
   * _(string) The path of the of the variable that the control represents._
* type
   * _(string) The name of the object type that this field takes._
* allow-scene-objects
   * _(bool) If this control accepts objects in the scene_
