Mouse events add new challenges not present with usual keyboard events: they include a location for the pointer.

This location only makes sense for a view if it can make it relative to the view itself - currently, views don't know *where* on the screen they are (if they are anywhere at all).

Mouse events are provided by the backend with absolute coordinates. Here are some solutions for what happens next.

## Solution 1: Relative event position

In this situation, when a parent views forwards an event to its child, it modifies the event location to make it relative to the child's viewport. Problem: locations currently use `usize`.

* Solution 1.a: only forward mouse events that fit in the child viewport, so the location is always positive.
  * **Pro**: very small impact on the overall architecture
  * **Con**: add some complexity, since some events should not be forwarded (when outside of the screen)
* Solution 1.b: include a `location: Option<Vec2>` in the mouse event. This location is relative, and `None` if the event is outside the view.
  * **Pro**: require less work in parent views than 1.a
  * **Con**: small inconsistencies (no location information for out-of-view events)
* Solution 1.c: use signed values in the location, and allow negative values.
  * **Pro**: small impact on overall architecture
  * **Con**: need to deal with differently signed values

## Solution 2: Embed the offset in the event

Similar to solution 1.c, but instead of signed values, events would include both the absolute value and the absolute offset of the view. Parent views are responsible for updating this offset when forwarding events.

* **Pro**: small impact on overall architecture
* **Con**: make the `Event` type larger

## Solution 3: Include offset in separate Context

In this solution, the `View::on_event` method is updated to take an additional `event::Context` argument. This context would currently only include the absolute offset of the view. Child views can then compare the mouse event location and the offset to determine the relative position.

* **Pro**: events don't need to be "relativized" (but the context needs to be updated)
* **Pro**: `Context` *could* be extended to include more information on the view chain.
* **Con**: larger impact (changes the `View` trait)
* **Con**: `Context` only useful for mouse events.

## Conclusion

I'll probably go with solution 2, since the size increase for the `Event` type is a rather remote concern.

A cleaner structure for mouse events would also be a nice thing.