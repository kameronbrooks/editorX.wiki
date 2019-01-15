# EditorX

EditorX is an framework for building custom windows in the Unity editor. It was designed to use a different design paradigm than vanilla Unity editor scripting. I will touch on it's core concepts briefly in this summary and then expand upon the ideas in depth in this wiki. EditorX replaces Unity's immediate mode EditorUI with an element based design like HTML/javascript DOM. Window elements are persistent objects that communicate with the application via attached event listeners _(callbacks)_. Editor Windows are loaded from simple markup, similar to HTML page design. EditorX allows for simple and powerful styling of the elements in the window.

EditorX is extendable and easily supports custom element types and properties. 