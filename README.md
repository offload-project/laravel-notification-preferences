# Laravel Notification Preferences

[![Latest Version on Packagist](https://img.shields.io/packagist/v/offload-project/laravel-notification-preferences.svg?style=flat-square)](https://packagist.org/packages/offload-project/laravel-notification-preferences)
[![Tests](https://img.shields.io/github/actions/workflow/status/offload-project/laravel-notification-preferences/tests.yml?branch=main&label=tests&style=flat-square)](https://github.com/offload-project/laravel-notification-preferences/actions/workflows/tests.yml)
[![Build](https://img.shields.io/github/actions/workflow/status/offload-project/laravel-notification-preferences/release.yml?label=build&style=flat-square)](https://github.com/offload-project/laravel-notification-preferences/actions/workflows/release.yml)
[![Total Downloads](https://img.shields.io/packagist/dt/offload-project/laravel-notification-preferences.svg?style=flat-square)](https://packagist.org/packages/offload-project/laravel-notification-preferences)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg?style=flat-square)](LICENSE.md)

A Laravel package for managing user notification preferences with support for multiple channels, notification groups,
and automatic channel filtering — perfect for building notification settings UIs.

## Features

- **Automatic Filtering** — All notifications respect user preferences without code changes
- **Multiple Channels** — Support for mail, database, broadcast, SMS, or custom channels
- **Notification Grouping** — Organize notifications into logical groups (system, marketing, etc.)
- **Forced Channels** — Critical notifications that users cannot disable
- **Permission Gating** — Hook into Laravel's Gate to hide and block notifications users aren't authorized to receive
- **Bulk Operations** — Disable all emails, mute a group, or toggle notification types
- **Structured Output** — UI-ready table structure for building preference pages
- **Opt-in/Opt-out Defaults** — Configure default behavior at global, group, or notification level
- **Event Dispatching** — Listen for preference changes for audit logging or sync
- **Email Unsubscribe Links** — Signed URLs for one-click unsubscribe with `List-Unsubscribe` header support
- **Input Validation** — Prevents setting preferences for unregistered notifications/channels

## Table of Contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Managing Preferences](#managing-preferences)
- [Bulk Operations](#bulk-operations)
- [Explicit Control with Trait](#explicit-control-with-trait)
- [Forced Channels](#forced-channels)
- [Permission Gating](#permission-gating)
- [Per-Channel Defaults](#per-channel-defaults)
- [Events](#events)
- [Using the Facade](#using-the-facade)
- [Using the Interface](#using-the-interface)
- [Table Structure Output](#table-structure-output)
- [Inertia.js Integration](#inertiajs-integration)
- [Cache Management](#cache-management)
- [Exception Handling](#exception-handling)
- [Email Unsubscribe Links](#email-unsubscribe-links)
- [Uninstalling](#uninstalling)
- [Configuration Reference](#configuration-reference)
- [AI Coding Assistant Skill](#ai-coding-assistant-skill)
- [Testing](#testing)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)

## Requirements

- PHP 8.3+
- Laravel 11/12/13

## Installation

```bash
composer require offload-project/laravel-notification-preferences
```

Publish the config and migrations:

```bash
php artisan vendor:publish --tag=notification-preferences-config
php artisan vendor:publish --tag=notification-preferences-migrations
php artisan migrate
```

## Quick Start

**1. Add the trait to your User model:**

```php
use OffloadProject\NotificationPreferences\Concerns\HasNotificationPreferences;

class User extends Authenticatable
{
    use HasNotificationPreferences;
}
```

**2. Register your notifications** in `config/notification-preferences.php`:

```php
return [
    'channels' => [
        'mail' => ['label' => 'Email', 'enabled' => true],
        'database' => ['label' => 'In-App', 'enabled' => true],
    ],

    'groups' => [
        'system' => [
            'label' => 'System Notifications',
            'description' => 'Important system updates',
            'default_preference' => 'opt_in',
            'order' => 1,
        ],
    ],

    'notifications' => [
        \App\Notifications\OrderShipped::class => [
            'group' => 'system',
            'label' => 'Order Shipped',
            'description' => 'When your order ships',
            'order' => 1,
        ],
    ],
];
```

**3. Send notifications normally** — preferences are applied automatically:

```php
$user->notify(new OrderShipped($order));
```

## Managing Preferences

```php
// Set a preference
$user->setNotificationPreference(OrderShipped::class, 'mail', false);

// Check a preference
$enabled = $user->getNotificationPreference(OrderShipped::class, 'mail');

// Get all preferences
$preferences = $user->getNotificationPreferences();

// Get structured table for UI
$table = $user->getNotificationPreferencesTable();
```

## Bulk Operations

Convenient methods for "disable all emails" or "mute marketing" features:

```php
// Disable all emails
$user->setChannelPreferences('mail', false);

// Mute all marketing notifications for email
$user->setGroupPreferences('marketing', 'mail', false);

// Disable all channels for a notification type
$user->setNotificationChannelPreferences(OrderShipped::class, false);

// Reset all preferences to defaults
$user->resetNotificationPreferences();
```

All bulk methods return the count of updated preferences and automatically skip forced channels.

## Explicit Control with Trait

For granular control, use the `ChecksNotificationPreferences` trait in your notification:

```php
use OffloadProject\NotificationPreferences\Concerns\ChecksNotificationPreferences;

class OrderShipped extends Notification
{
    use ChecksNotificationPreferences;

    public function via($notifiable)
    {
        return $this->allowedChannels($notifiable, ['mail', 'database', 'broadcast']);
    }
}
```

## Forced Channels

Prevent users from disabling critical notifications:

```php
'notifications' => [
    SecurityAlert::class => [
        'group' => 'security',
        'label' => 'Security Alerts',
        'force_channels' => ['mail', 'database'],
    ],
],
```

## Permission Gating

Tie notifications to a Gate ability so users only see — and only receive — notifications they're authorized for. Works
with native policies, Spatie Permission, Bouncer, or any package that registers with Laravel's Gate.

**Option 1: Implement the interface** (recommended for notifications you own):

```php
use OffloadProject\NotificationPreferences\Contracts\AuthorizesNotification;

class OrderShipped extends Notification implements AuthorizesNotification
{
    public static function notificationAbility(): string
    {
        return 'view-orders';
    }
}
```

**Option 2: Declare the ability in config** (for notifications from other packages):

```php
'notifications' => [
    \Vendor\Package\SomeNotification::class => [
        'group' => 'system',
        'label' => 'Vendor notification',
        'ability' => 'view-orders',
    ],
],
```

When a user fails the Gate check:

- Dispatch is blocked across **all channels** — authorization overrides forced channels and self-filtering traits.
- The notification is hidden from `getPreferencesTable()` so the UI doesn't expose toggles for things they can't access.
- A `NotificationAuthorizationDenied` event is dispatched per blocked channel for observability.

The notification instance is passed to your Gate closure at dispatch time, so you can authorize against the payload:

```php
Gate::define('view-orders', function (User $user, ?OrderShipped $notification = null) {
    // $notification is null when called from the preferences UI (no instance exists)
    if ($notification) {
        return $user->can('view', $notification->order);
    }
    return $user->can('view-orders');
});
```

## Per-Channel Defaults

Set specific channels enabled by default:

```php
'notifications' => [
    OrderShipped::class => [
        'group' => 'system',
        'label' => 'Order Shipped',
        'default_channels' => ['mail', 'database'], // Only these enabled by default
    ],
],
```

## Events

The package dispatches events when preferences change:

```php
use OffloadProject\NotificationPreferences\Events\NotificationPreferenceChanged;

Event::listen(NotificationPreferenceChanged::class, function ($event) {
    // $event->preference - The NotificationPreference model
    // $event->user - The user who changed the preference
    // $event->wasCreated - Whether this was a new preference or update
});
```

`NotificationAuthorizationDenied` is dispatched whenever a notification is blocked by a failing Gate check (
see [Permission Gating](#permission-gating)):

```php
use OffloadProject\NotificationPreferences\Events\NotificationAuthorizationDenied;

Event::listen(NotificationAuthorizationDenied::class, function ($event) {
    // $event->notifiable   - The user the notification was being sent to
    // $event->notification - The notification instance
    // $event->channel      - The channel that was blocked
    // $event->ability      - The Gate ability that failed
});
```

## Using the Facade

For quick access without dependency injection:

```php
use OffloadProject\NotificationPreferences\Facades\NotificationPreferences;

// Check if a channel is enabled
NotificationPreferences::isChannelEnabled($user, OrderShipped::class, 'mail');

// Set a preference
NotificationPreferences::setPreference($user, OrderShipped::class, 'mail', false);

// Get structured table for UI
NotificationPreferences::getPreferencesTable($user);

// Discover registered configuration
NotificationPreferences::getRegisteredChannels();    // ['mail', 'database']
NotificationPreferences::getRegisteredGroups();      // ['system', 'marketing']
NotificationPreferences::getRegisteredNotifications(); // [OrderShipped::class, ...]
```

## Using the Interface

For dependency injection and testing, use the interface:

```php
use OffloadProject\NotificationPreferences\Contracts\NotificationPreferenceManagerInterface;

class NotificationPreferenceController
{
    public function __construct(
        private NotificationPreferenceManagerInterface $manager
    ) {}

    public function update(Request $request)
    {
        $this->manager->setPreference(
            $request->user(),
            $request->notification_type,
            $request->channel,
            $request->enabled
        );
    }
}
```

## Table Structure Output

The `getNotificationPreferencesTable()` method returns UI-ready data:

```php
[
    [
        'group' => 'system',
        'label' => 'System Notifications',
        'description' => 'Important system updates',
        'notifications' => [
            [
                'type' => 'App\Notifications\OrderShipped',
                'label' => 'Order Shipped',
                'description' => 'When your order ships',
                'channels' => [
                    'mail' => ['enabled' => true, 'forced' => false],
                    'database' => ['enabled' => true, 'forced' => false],
                ],
            ],
        ],
    ],
]
```

## Inertia.js Integration

Share preferences via middleware:

```php
// app/Http/Middleware/HandleInertiaRequests.php
public function share(Request $request): array
{
    return [
        ...parent::share($request),
        'notificationPreferences' => fn () => $request->user()?->getNotificationPreferencesTable(),
    ];
}
```

## Cache Management

Preferences are cached for performance (default: 24 hours). Configure the TTL in your config:

```php
// config/notification-preferences.php
'cache_ttl' => 1440, // minutes (default: 24 hours)
```

Clear caches when needed:

```php
use OffloadProject\NotificationPreferences\Contracts\NotificationPreferenceManagerInterface;

$manager = app(NotificationPreferenceManagerInterface::class);

// Clear all cached preferences for a user
$manager->clearUserCache($userId);

// Clear the memoized config cache (useful after runtime config changes)
$manager->clearConfigCache();
```

## Exception Handling

The package validates all inputs and throws specific exceptions with helpful messages:

```php
use OffloadProject\NotificationPreferences\Exceptions\InvalidNotificationTypeException;
use OffloadProject\NotificationPreferences\Exceptions\InvalidChannelException;
use OffloadProject\NotificationPreferences\Exceptions\InvalidGroupException;

try {
    $user->setNotificationPreference('UnregisteredNotification', 'mail', false);
} catch (InvalidNotificationTypeException $e) {
    // "Notification type 'UnregisteredNotification' is not registered...
    //  Add it to the 'notifications' array in 'config/notification-preferences.php'."
}

try {
    $user->setNotificationPreference(OrderShipped::class, 'sms', false);
} catch (InvalidChannelException $e) {
    // "Channel 'sms' is not registered... Available channels: mail, database."
}

try {
    $user->setGroupPreferences('nonexistent', 'mail', false);
} catch (InvalidGroupException $e) {
    // "Group 'nonexistent' is not registered... Available groups: system, marketing."
}
```

## Email Unsubscribe Links

The package can generate signed URLs that let users unsubscribe directly from emails — no login required. It also
supports `List-Unsubscribe` headers for native unsubscribe buttons in Gmail, Apple Mail, and other clients (RFC 8058).

### Adding Unsubscribe Links to Notifications

Use the `HasUnsubscribeUrl` trait on your notification class:

```php
use OffloadProject\NotificationPreferences\Concerns\HasUnsubscribeUrl;

class OrderShipped extends Notification
{
    use HasUnsubscribeUrl;

    public function toMail($notifiable): MailMessage
    {
        return $this->withUnsubscribeHeaders(
            (new MailMessage)
                ->line('Your order has shipped!')
                ->action('Unsubscribe', $this->getUnsubscribeUrl($notifiable)),
            $notifiable
        );
    }
}
```

`withUnsubscribeHeaders()` adds `List-Unsubscribe` and `List-Unsubscribe-Post` headers so email clients can show native
unsubscribe buttons. The `getUnsubscribeUrl()` method generates a signed URL you can place anywhere in the email body.

### Generating URLs Directly

You can also generate URLs from the user model or facade:

```php
// From the user model
$url = $user->notificationUnsubscribeUrl(OrderShipped::class);
$url = $user->notificationResubscribeUrl(OrderShipped::class);

// From the facade
use OffloadProject\NotificationPreferences\Facades\NotificationPreferences;

$url = NotificationPreferences::unsubscribeUrl($user, OrderShipped::class);
$url = NotificationPreferences::resubscribeUrl($user, OrderShipped::class);

// For a specific channel (defaults to 'mail')
$url = NotificationPreferences::unsubscribeUrl($user, OrderShipped::class, 'database');
```

### How It Works

When a user clicks the unsubscribe link, the package:

1. Validates the signed URL (tamper-proof, no auth required)
2. Disables the notification type for that channel
3. Returns a JSON response, or redirects to your configured URL

The POST method is also supported for RFC 8058 one-click unsubscribe from email clients.

### Configuration

```php
// config/notification-preferences.php
'unsubscribe' => [
    // Whether to register unsubscribe routes
    'enabled' => true,

    // Route prefix for unsubscribe/resubscribe endpoints
    'route_prefix' => 'notification-preferences',

    // Middleware for the unsubscribe routes
    'middleware' => ['web'],

    // Signed URL TTL in minutes (null for permanent/non-expiring)
    'url_ttl' => null,

    // Redirect to this URL after unsubscribing (with status, notification_type, and channel query params)
    // Set to null to return a JSON response instead
    'redirect_url' => null,

    // Enable resubscribe functionality
    'resubscribe_enabled' => true,
],
```

### Redirect Example

When `redirect_url` is set, users are redirected after unsubscribing:

```php
'redirect_url' => '/notification-settings',
// Redirects to: /notification-settings?status=unsubscribed&notification_type=App\Notifications\OrderShipped&channel=mail
```

This lets you handle the confirmation page in your own frontend (Blade, Inertia, Livewire, etc.).

## Uninstalling

```bash
php artisan notification-preferences:uninstall --force
composer remove offload-project/laravel-notification-preferences
rm config/notification-preferences.php
```

## Configuration Reference

### Global Options

| Option               | Type   | Description                                             |
|----------------------|--------|---------------------------------------------------------|
| `default_preference` | string | `opt_in` or `opt_out` for all notifications             |
| `cache_ttl`          | int    | Cache duration in minutes (default: 1440 = 24h)         |
| `table_name`         | string | Database table name (default: notification_preferences) |
| `user_model`         | string | User model class (default: App\Models\User)             |

### Channels

| Option    | Type   | Description                                  |
|-----------|--------|----------------------------------------------|
| `label`   | string | Display name for UI                          |
| `enabled` | bool   | Whether channel is available (default: true) |

### Groups

| Option               | Type   | Description                              |
|----------------------|--------|------------------------------------------|
| `label`              | string | Display name for UI                      |
| `description`        | string | Optional description for UI              |
| `default_preference` | string | `opt_in` or `opt_out` (overrides global) |
| `order`              | int    | Sort order in UI                         |

### Notifications

| Option               | Type   | Description                                                                                                                                           |
|----------------------|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `group`              | string | Group key this notification belongs to                                                                                                                |
| `label`              | string | Display name for UI                                                                                                                                   |
| `description`        | string | Optional description for UI                                                                                                                           |
| `default_preference` | string | `opt_in` or `opt_out` (overrides group)                                                                                                               |
| `default_channels`   | array  | Specific channels enabled by default                                                                                                                  |
| `force_channels`     | array  | Channels that cannot be disabled                                                                                                                      |
| `ability`            | string | Gate ability the user must pass to receive (also hides from preferences UI). Prefer the `AuthorizesNotification` interface for notifications you own. |
| `order`              | int    | Sort order within group                                                                                                                               |

### Unsubscribe

| Option                | Type         | Description                                               |
|-----------------------|--------------|-----------------------------------------------------------|
| `enabled`             | bool         | Register unsubscribe routes (default: true)               |
| `route_prefix`        | string       | URL prefix for routes (default: notification-preferences) |
| `middleware`          | array        | Middleware stack for routes (default: ['web'])            |
| `url_ttl`             | int\|null    | Signed URL expiration in minutes (null = permanent)       |
| `redirect_url`        | string\|null | Redirect after action, or null for JSON response          |
| `resubscribe_enabled` | bool         | Register resubscribe route (default: true)                |

## AI Coding Assistant Skill

This package ships a [Laravel Boost](https://skills.laravel.cloud/) skill so coding assistants (Claude Code, Cursor,
etc.) follow the package's conventions when generating code. Install it in your app with:

```bash
php artisan boost:add-skill offload-project/laravel-notification-preferences
```

The skill source lives at [`skills/SKILL.md`](skills/SKILL.md).

## Testing

```bash
composer test
```

## Contributing

Contributions are welcome! Please see the documents below before getting started.

- [Contributing Guide](CONTRIBUTING.md) — setup, workflow, commit conventions, and PR process
- [Code of Conduct](CODE_OF_CONDUCT.md) — expectations for participation in this project

## Security

- [Security Policy](SECURITY.md) — how to report a vulnerability privately

## License

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.
