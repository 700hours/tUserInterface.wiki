<h3>Methods</h3>
<hr>
<b>Drag(Rectangle element)</b><br><br>
This method in particular is useful for left-click+hold to move rectangles around. These rectangles are basically seen as hitboxes for UIs that use something like Utils.DrawInvBG (for whatever the API method is). Bare in mind to get this to work without UI drawing lagging behind usually means putting it into a hook that has the positions, like the Vector2, updated ``now`` rather than ``later``.
<br><br>
<b>Resize(this Rectangle element)</b><br><br>
This is am extension of the Rectangle struct. To be honest I don't remember much about this. It does not draw resize UI mouse graphics, but it could be made to. So you'd have to somehow make it obvious to the end-user that the UI element can be resized. I think this works, but to be honest I never really used this practically in any mod.
<br><br>
<b>RelativeMouse</b><br><br>
Here we see the usage of clicking something or having some object with a hitbox struck, and you'd like to see a relative point to weird it was hit or clicked. These methods will basically do that, and some return a Point struct with the relative position. ``Drag`` itself uses this.
<br>
<h3>Helper class</h3>
<hr>
<br>
This class in particular has some PInvoke in it primarily for getting Left and Right clicks when the Vanilla Terraria game does not provide. Rare, but it was helpful in some cases. This can even make a Click occur.