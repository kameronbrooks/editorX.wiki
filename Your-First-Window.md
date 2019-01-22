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

--- 
### Lets take this to the next level...

For this section, I am only going to show the markup text. The rest of the class stays the same. This markup text can come from anywhere, it does not have to be a variable inside of the OnLoadWindow method. It can be a static variable, field in the class, it can come from a file in the project or even come from a url if you want. You just need to call `LoadFromMarkup` inside your window class OnLoadWindow method and pass in the markup data. 

```html
<div layout-type='vertical'>
   <div layout-type='horizontal'>
      <img texture='Assets/MyFolder/MyImages/image.png' width='128' height='128'></img>
      <div name='title' font-size='20' color='#111111'> Title </div> 
   </div>
   <div layout-type='horizontal'>
      <img name='status-img' texture='Assets/MyFolder/MyImages/image_status.png' width='24' height='24'></img>
      <div color='#555555'> This is the subtitle. </div> 
   </div>
   <intfield label='Your number here' name='myint'></intfield>
</div>
```

There is a lot going on in this one. I will break it down line-by-line

`<div layout-type='vertical'>` First, we start by creating a **Div** element. We set the **layout-type** to **"vertical"**. This means all the child elements will stack vertically. 

`<div layout-type='horizontal'>` Next, we create another **Div** element. This one has a horizontal layout type, meaning that its child elements will stack from left to right.

`<img texture='Assets/MyFolder/MyImages/image.png' width='128' height='128'></img>` Inside the div, we create an **Img** element that displays a texture. The texture that it displays is defined by the path in the **texture** attribute. We also specify that the **width** and **height** of the image should be **'128'**.

`<div name='title' font-size='20' color='#111111'> Title </div>` We then create a new div that will be next to the image. We specify that the font size should be **'20'** and color of the text in this field should be **'#111111' (dark grey)**. The text that will be displayed inside this div is **Title**

`</div>` We close the horizontal div

`<div layout-type='horizontal'>` We create a new horizontal div, that will be below the first one

`<img name='status-img' texture='Assets/MyFolder/MyImages/image_status.png' width='24' height='24'></img>` Next, we create another **Img** with the name **'status-img'**. This time the size is 24x24

`<div color='#555555'> This is the subtitle. </div> ` This is another **Div** with slightly different colored text 

`</div>` Close the horizontal div

`<intfield label='Your number here' name='myint'></intfield>` Then we create a new **IntField** with the name **myint**. The label on this field says **'Your number here'"**


For anyone who is familiar with HTML, the markup looks kind of similar. The same concepts apply.

---

### Getting Fancy

For this section, we will be adding the the c# MyWindow class again, create a new method called MyCallback 

```c#
   // ...
   
   protected void MyCallback(Element elem, Event e) {
      
      Debug.Log("Value Changed to " + elem.GetProperty("value"));
   }
   // ...

```

Now, we have a callback that we can call with EditorX. _(The callback must return void and accept 2 arguments, an Element and an Event)_

```html
<div>
   <intfield name='myint' change='MyCallback'></intfield>
</div>
```

In this markup, we are creating an **IntField** by the name of **"myint"**. We are adding an event listener to the element so that every time the value in this field changes, the method **MyCallback** is called. So now anytime you change the value in the int field, "Value Changed to (value)" will show in the Unity debug log. 
