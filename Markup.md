## Markup

The markup language used with EditorX is a very loose generalized type of markup language, reminiscent of popular markup languages like HTML and XML. The document is broken up into **Tags** which represent elements in the document. 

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

### Attributes

Inside the opening tag, you can specify an element's **attributes**. **Attributes** are key-value pairs that specify data about the element that a tag represents. 

```xml
<element name='Foo'></element>
```

In this example, the element of type element has the attribute "name" and its value is **"Foo"**