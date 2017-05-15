Currently, `View::on_event` receives a single event, not knowing who forwarded this event.

Knowing the parent chain can be useful to identify oneself (for easy self-finding callbacks).