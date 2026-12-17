# Events and the audit log

**For:** developers of modules, and admins who read the **Audit log** screen.

When something happens on a website, SightPress tells the modules with an event, and the audit log records most of
them, with who did it and when. Admins read the log on the **Audit log** screen (permission **View the audit log**).

These tables are made from the code of this version of SightPress, so they list every event and every action.

## Events

A module listens to an event with `$registrar->subscribers()->listen(EventClass::class, Listener::class)`: see the
[module interface](module-interface.md). Events are in `SightPress\Module\Event`, are part of the stable event list
(the 1.0 API), and carry values that core keeps as enums as strings. "In the audit log" says whether core records it.

--8<-- "reference/events.md"

## Audit log actions

Each entry of the audit log has an action name, such as `page.publish`, and a sentence that says what happened (the
"…" are filled in with the page, the person or the value). Modules add actions of their own with
`SightPress\Module\Audit\AuditTrail`; their names start with the module's id.

--8<-- "reference/audit-actions.md"
