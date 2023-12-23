This function allows to create hint which is attached to entity.

You can use this on anything which is considered as entity, so don't use this on something that is part of map (like walls etc.) [1].
 
Hint will also follow this entity till it's removed with `RemoveGIHint()`


⚠ Warning! `icon`, `text` and `pos` variables must be provided! Otherwise, the hint will not get created!

ℹ The 4th variable, `(snd)` is optional and it's not required. if you do not want to have a sound to play, use a `nil` value.

Example:

```
CreateGIHint("bulb", "This is my own Hint!", self, nil)
timer.Simple(5, function() RemoveGIHint(self) end)
```
This code will create hint with Bulb icon, Text "This is my own Hint!" on entity inside their lua file without any sound.
After 5 seconds, hint will be deleted.

[1] Doors, Buttons, Triggers etc. are entities, so even if they are part of map `CreateHIHint()` can be used on them.