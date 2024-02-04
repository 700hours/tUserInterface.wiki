<h2>UiHelper Class</h2>
Here contained are the many UI methods for drawing UI. Most of it uses ``Utils`` straight from Terraria, like ``UI.DrawInvBG`` which draws, as you would guess maybe, a box with rounded corners that can be any width or height (not just the Inventory squares).
<h3>Methods</h3>
<b>InBoundsUI(ListBox listbox)</b>
While this looks like a listbox only method, presumably if you want to modify this method, it can work with Rectangles as well. It really just uses the ``listbox`` element hitbox regardless. This method will keep the UI element, when dragged, within the Terraria window bounds.
<h2>ListBox class</h2>
This class is notorious for being slightly difficult to use. But bear in mind, it's really not too bad... Okay basically if you understand UI code and want to work with its source, feel free. But nonetheless, it works well enough. So there's a few options with it, like drawing text entries, click-able text entries, and then both but with icons to the left of the entries.
<h2>Scoll class</h2>
Here we have the class that is used primarily with the ``ListBox`` class. I never really got around to fixing the fact that it scrolls a little bit off the button of the UI elements. But ignoring this little flaw, it does alright. I think it intakes mouse scrolling, dragging, and even the keyboard up and down arrows.
<h2>TextBox class</h2>
I don't remember much about this class. Keeping text within the box was a little roughshod but it can be done.
<h2>Container class</h2>
This class has the Vanilla style of holding a texture, or even an Item within it's bounds. It takes a bit of manual work, but it can be done.
<h2>Button class</h2>
Here are the buttons. These are used in the ``ListBox`` class for the click-able entries, but also for areas that require "Yes" "No" or "Cancel" as you can imagine.
<h2>InputBox class</h2>
Here is a box that allows for text entry.