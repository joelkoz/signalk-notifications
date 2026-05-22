# Notifications Manager for Signal K

This plugin provides a web application to manage Signal K notifications. It keeps notification history in a local database.

It also provides optional support for mobile push notifications via Pushover. You need to create your own Pushover account, register your own application and provide API and User keys in plugin settings.

## Pushover ignored paths

Use `Notification paths to ignore for Pushover` in the plugin settings to list notification paths that should not be sent via Pushover. These notifications are still stored and shown by the plugin.

Paths may be entered with or without the `notifications.` prefix, and matching is case-insensitive. For example, both `notifications.electrical.foo` and `electrical.foo` match the same notification type.

`*` may be used as a wildcard for one path segment. For example, `notifications.electrical.chargers.276.*.Ripple` matches phase-specific Ripple notifications for charger 276.

Paths without wildcards are exact matches. For example, `notifications.electrical.chargers.276.Ripple` matches `notifications.electrical.chargers.276.ripple`, but does not match `notifications.electrical.chargers.276.l2.Ripple`.
