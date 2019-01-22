## Markup

The markup language used with EditorX is a very loose generalized type of markup language, reminiscent of popular markup languages like HTML and XML. The document is broken up into **Tags** which represent elements in the window. 

### Tags

A tag is an entity that specifies an element type, contains data, and implies an element's position in the document tree. The anatomy of a tag is as follows:
```xml
<element></element>

<element property='value'></element>

<element property='value' property2='value'></element>
```
The tag is angle bracket `<` followed by the element name followed by zero or more attributes and then a closing angle bracket `>`

Every tag must have a closing tag that consists of an angle bracket and forward slash `</` followed by the element name and a closing bracket `>`

In between the opening and closing tags, you can put "child" tags or other content. 
```xml
<element> Content </element>

<element> <subelement></subelement> </element>
```

If the element has no children, you can also use a **singular tag** instead of an open-close pair. A singular tag opens and closes itself by adding a `/` (forward-slash) before the ending angle-bracket of the tag. 

```xml
<element />
```

This is good for any elements that cannot have children. This is a clearer and simpler representation for elements like inputs and buttons, where it does not make sense to have a place to put children elements inside.

More examples:

```xml
<button value="ClickMe" click="Function1" />

<textfield change="OnChange" />
```

### Attributes

Inside the opening tag, you can specify an element's **attributes**. **Attributes** are key-value pairs that specify data about the element that a tag represents. 

```xml
<element name='Foo'></element>
```

In this example, the element of type element has the attribute "name" and its value is **"Foo"**