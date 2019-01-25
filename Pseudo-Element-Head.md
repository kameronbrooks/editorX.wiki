## Head

The Head pseudo-element must be the first element on the page. It is not a mandatory tag, but if your markup does have a head tag, it must be the first tag otherwise you will get an error. 




**Example**

```xml
<head></head>
<head />
```

- - -

**Unique Attributes**

* skin
   * _(string) the path to the GUISkin file that you want the page to use_
* wants-mouse-move
   * _(bool) true if the page wants to receive mousemove events from the editor_
* auto-repaint
   * _(bool) true if window repaints on editor update_
* background-color
   * _(color) the background color of the page_
* background
   * _(string) the path the a background image for the window
* font
   * _(string) the path to a font file to use for the page
