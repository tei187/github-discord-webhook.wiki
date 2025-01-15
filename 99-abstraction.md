# Abstraction & extending

This wiki page explains how to use the abstraction of classes in the github-discord-webhook package, specifically focusing on `MessageAbstract.php` and `PayloadAbstract.php`.

## Payload
The `PayloadAbstract` class is the base for creating payload objects that represent GitHub webhook events. It implements the `PayloadInterface` and provides common functionality for all payload types.

### Key features:
1. **Event Information**: Stores event type, subject, and action.
2. **Raw Payload**: Keeps the original JSON payload.
3. ~~**Allowed Status**: Determines if the payload is allowed to be processed.~~ <small>*(not since 1.1.0, allowed status evaluation handled within webhook profile)*</small>

### How to extend:
1. Create a new class that extends PayloadAbstract:
2. Implement the `parse()` method to define how the payload is processed and stored.
3. Set correct event path designation by using assigning appropriate `event`, `subject`, and `action` protected properties. At this point you should have something like this:
    ```php
    use tei187\GitDisWebhook\Payloads\Abstract\PayloadAbstract;

    class MyCustomPayload extends PayloadAbstract {
        protected  string $event   = 'event-name';   // first level in array,  e.g. "push"
        protected ?string $subject = 'subject-name'; // second level in array, e.g. "branches" (or null, if not applicable)
        protected ?string $action  = 'action-name';  // third level in array,  e.g. "created"  (or null, if not applicable)

        public function parse(string $payload): self {
            $data = json_decode($payload, true);
            
            // (...)

            return $this;
        }
    }
    ```
4. Use the `getDottedPath()` or `getEventPath()` methods to get a representation of the event structure. The path will have to coincide with array structure in configuration.
5. Optionally, you may also use specific traits to handle specific event types. Look into `/tei187/GitDisWebhook/Traits/` namespace for available traits and their documentation.

### Specific abstract classes
Payloads use also more direct abstraction classes crafted more narrowly towards specific event type, using appropriate traits. They are available within `tei187/GitDisWebhook/Payloads/Abstract` namespace:
- `BranchAbstract`
- `CommitAbstract`
- `PingAbstract`
- `ReleaseAbstract`
- `TagAbstract`

Refer to these source files documentation for more info.

## Message
The `MessageAbstract` class serves as a base for creating message objects that can be sent to Discord webhooks. It implements the `MessageInterface` and provides common functionality for all message types.

### Key features:
1. **Webhook Association**: Each message is associated with a `WebhookInterface` object.
2. **Message Content**: Stores the message content to be sent.
3. **Send Status**: Tracks whether the message has been successfully sent.

### How to extend:
1. Create a new class that extends `MessageAbstract`:
2. Implement the `create()` method to define how the message content is generated. At this point you should have something like this:
    ```php
    use tei187\GitDisWebhook\Messages\MessageAbstract;

    class MyCustomMessage extends MessageAbstract {
        protected function create() {
            // Implement the logic to create your message content
            $this->message = "Your custom message here";
        }
    }
    ```
3. Use the `send()` method to send the message to the associated webhook.

## Best Practices
1. Always implement the abstract methods (`create()` for MessageAbstract and `parse()` for PayloadAbstract).
2. Use type hinting and return types for better code clarity and error prevention.
3. Leverage the provided traits and interfaces for consistent functionality across your custom classes.