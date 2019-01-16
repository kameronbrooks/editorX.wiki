## Elements 

For the status of planned element types see [this](https://github.com/kameronbrooks/editorX/projects/1)

**Element** 

The element class is the building block of the EditorX UI. All GUI elements must extend this class. The Element class represents a unit of UI data. Usually this is in the form of a Control. _(Buttons, Textboxes, Object Fields, etc.. are all examples of UI Elements). Elements are serializable, and therefore can survive an assembly reload without losing data. _They derive from the ScriptableObject class, so you can not create them by calling their constructor._

**ValueElement** 

Any Element that contains a value, such as an input field, derived from the `ValueElement` class. The ValueElement class itself derives from the Element class, but it adds the ability to set and get a value.

- - -

**Element Markup**

Every C# class that extends the Element base class, has a corresponding tag in markup. The markup tag is always just the lower case version of the C# class name. The tag is the representation of the Element expressed via [markup](Markup).

