## Creating your First Window

First, create a new class that extends `EditorX.Window`

```c#
// C#
// My window class

public class MyWindow : EditorX.Window {

   // You need this method to create a menu item in the "Tools" dropdown so you can open your window
   [MenuItem("Tools/MyWindow")]
   public static void Main() {
      EditorWindow.GetWindow<MyWindow>();
   }

   // ...
   protected override void OnOpen() {

   }

   protected override void OnClose() {

   }

   protected override void OnLoadWindow() {

   }
}

```

Excellent! You now have an empty window. Next lets add some text.

```c#
   // ...
   // Inside the OnLoadWindow method
   protected override void OnLoadWindow() {
      // The page layout markup
      string src = @"
                    Hello World.
                    ";
      // Load that text into the window
      LoadFromMarkup(src);
   }
   // ...

```

Nice! You now have a page that says "Hello World." Lets do some other good stuff. Lets make the text red

```c#
   // ...
   // Inside the OnLoadWindow method
   protected override void OnLoadWindow() {
      // The page layout markup
      string src = @"
                    <div color='red'>
                       Hello World.
                    </div>
                    ";
      // Load that text into the window
      LoadFromMarkup(src);
   }
   // ...

```
Now the text is red! You are now a wizard of Editor GUI! Lets examine what the markup is doing here. 

`<div color='red'> ` Creates a new **Div** element, and sets the property **color** to **"red"**

`   Hello World.   ` Inside of the **Div** element, we place some text "Hello World."

`</div>            ` We close the **Div** tag, we are no longer "inside" this element

