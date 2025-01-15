# Webhook overrides

In the webhook configuration, you can specify overrides for event processing allowance and message handling. These overrides are defined in the `config/webhooks.php` file for each webhook.

## Structure

The overrides are specified under the `overrides` key for each webhook configuration:

```php
'webhook-name' => [
    // ... other configurations ...
    'overrides' => [
        'allowed' => [],
        'messages' => [],
    ]
],
```

## Types of Overrides

### Allowed Events

The `allowed` array in the overrides section allows you to override the default event acceptance settings. You can specify which events are allowed or disallowed for this particular webhook.

Example:
```php
'allowed' => [
    'push' => true,
    'pull_request.opened' => false,
],
```

### Message Handlers

The `messages` array in the overrides section allows you to specify custom message handler classes for specific events.

Example:
```php
'messages' => [
    'push' => 'App\Handlers\CustomPushHandler::class',
    'pull_request.closed' => 'App\Handlers\CustomPullRequestClosedHandler::class',
],
```

## Usage

To use overrides:

1. In your `config/webhooks.php` file, locate the webhook configuration you want to modify.
2. Under the `overrides` key, add your custom configurations for `allowed` and `messages`.
3. The overrides will take precedence over the default configurations specified in `allowed.php` and `messages.php` configuration files.

Remember that overrides are specific to each webhook configuration, allowing for fine-grained control over event processing and message handling on a per-webhook basis.
