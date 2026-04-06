
Expose an invokable wildcard listener as a PSR-14 listener provider.

***

* Full name: `\FastForward\EventDispatcher\ListenerProvider\WildcardListenerProvider`
* This class implements:
  `ListenerProviderInterface`
* This class is an **Abstract class**

## Methods

### __invoke

Handle the provided event.

```php
public __invoke(object $event): void
```

* This method is **abstract**.
**Parameters:**

| Parameter | Type       | Description                     |
|-----------|------------|---------------------------------|
| `$event`  | **object** | event emitted by the dispatcher |

***

### getListenersForEvent

Yield the current listener for any dispatched object.

```php
final public getListenersForEvent(object $event): iterable<callable>
```

* This method is **final**.
**Parameters:**

| Parameter | Type       | Description            |
|-----------|------------|------------------------|
| `$event`  | **object** | event being dispatched |

**Return Value:**

matching listeners

***
