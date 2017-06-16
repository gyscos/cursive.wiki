Mouse events add new challenges not present with usual keyboard events: they include a location for the pointer.

This location only makes sense for a view if it can make it relative to the view itself - currently, views don't know *where* on the screen they are (if they are anywhere at all).

Mouse events are provided by the backend with absolute coordinates. Here are some solutions for what happens next.

## Solution 1: Relative event position

In this situation, when a parent views forwards an event to its child, it modifies the event location to make it relative to the child's viewport. Problem: locations currently use `usize`.

* Solution 1.a: only forward mouse events that fit in the child viewport, so the location is always positive.
* Solution 1.b: use signed values in the location, and allow negative values.

## Solution 2: Embed the offset in the event

Similar to solution 1.b, but instead of signed values, events would include both the absolute value and the absolute offset of the view. Parent views are responsible for updating this offset when forwarding events.

## Solution 3: Include offset in separate Context

In this solution, the `View::on_event` method is updated to take an additional `event::Context` argument. This context would currently only include the absolute offset of the view. Child views can then compare the mouse event location and the offset to determine the relative position.