
# Handlers & helpers

## Handlers
The `tei187\GitDisWebhook\Handlers` namespace contains several handler classes that provide utility functions and manage various aspects of the webhook processing. Here's an overview of each handler:

### ArrayHandler
`ArrayHandler` provides utility methods for working with arrays and objects.
- `getValueByDotNotation($array, $path)`: Retrieves a value from an array or object using dot notation.
- `filterNulls($array)`: Filters an array, removing null, empty, or whitespace-only elements.

### ConfigHandler
`ConfigHandler` is responsible for loading configuration files.
- `load(ConfigKeys|string|null $config)`: Loads configuration from specified file paths or returns all configs if null is provided, by `tei187\GitDisWebhook\Enums\ConfigKeys`.

### OverridesHandler
`OverridesHandler` manages and applies overrides to webhook payloads.
- `handle(WebhookInterface $webhook, ?array $config = null, ?OverrideType $type = null)`: Applies overrides to a webhook payload for message classes and allowed states.
- `load(WebhookInterface $webhook, ?array $config = null)`: Checks if the event has overrides defined in the configuration.

### PayloadResolver
`PayloadResolver` processes and interprets payloads received from Git-based webhooks.
- `find(string $payload, array $payloadsConfig)`: Determines which payload class should be loaded based on the GitHub event and payload content.
- `pushEventType(\stdClass $payload)`: (private) Resolves whether a push event is about tags, branches, or general commits.

### ResponseHandler
`ResponseHandler` manages HTTP responses for the webhook.
- `send(string $message, string $type, int $statusCode)`: Sends a JSON response with the specified message, type, and HTTP status code.

## Helpers
The `tei187\GitDisWebhook\Helpers` namespace contains utility classes that provide various helper functions for the webhook processing. Here's an overview of each helper:

### Logger
`Logger` provides a simple logging utility for the application.
- `init()`: Initializes the logging configuration for the application.
- `log($message, $level = 'info')`: Logs a message with the specified log level.

The log file is located at `logs/php-error.log` relative to the application root directory.

### UrlParser
`UrlParser` provides a set of utility methods for parsing and extracting information from URLs (basically a wrapper for `parse_url()`).
- `extractWebhookName(string $url)`: Extracts the webhook name from a given URL.
- `extractDomain(string $url)`: Extracts the domain from the given URL.
- `extractProtocol(string $url)`: Extracts the protocol from the given URL.
- `extractPort(string $url)`: Extracts the port from the given URL.
- `extractPath(string $url)`: Extracts the path from the given URL.
- `extractQuery(string $url)`: Extracts the query string from the given URL.
- `extractFragment(string $url)`: Extracts the fragment from the given URL.
- `extractUser(string $url)`: Extracts the username from the given URL.
- `extractPass(string $url)`: Extracts the password from the given URL.
- `extract(string $url, PathExtracts $type = null)`: Extracts the specified type of information from the given URL, by `tei187\GitDisWebhook\Enums\PathExtracts`.