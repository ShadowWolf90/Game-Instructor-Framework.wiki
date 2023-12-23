This function allows to create hint on provided position.

This hint will stay in place where it was called, that means it wont be attached to entity if its called on it.
Function can be called on anything.

⚠ Warning! icon, text, pos and uniqueID variables must be provided! Otherwise, the hint will not get created!

⚠ UniqueID is for easier deletion or edit of hint. Calling multiple times this function without changing ID will replace hint with new icon, text. You can use this to change hint to you liking and situation.


ℹ `pos` must be a Vector. Like `ent:GetPos()` or `Vector(5, 10, 15)`.

Example:
```
CreateGIVectorHint("point_down", "Go here!", Vector(50, 100, 0), "beep1", "GoHereMarker")
timer.Simple(10, function() RemoveGIVectorHint("GoHereMarker") end)
```

This code will create hint with "point_down" icon, text "Go here!" on position XYZ: (50, 100, 0) which will play sound "beep1" and with UniqueID "GoHereMarker".
After 10 seconds, this marker will be removed.



