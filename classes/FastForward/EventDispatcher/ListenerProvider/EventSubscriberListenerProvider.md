
Adapt Symfony event subscribers to a PSR-14 listener provider.

Subscribers are indexed by event name and yielded in descending priority order.

***

* Full name: `\FastForward\EventDispatcher\ListenerProvider\EventSubscriberListenerProvider`
* This class is marked as **final** and can't be subclassed
* This class implements:
  `ListenerProviderInterface`
* This class is a **Final class**

## Methods

### __construct

Register the initial event subscribers.

```php
public __construct(\Symfony\Component\EventDispatcher\EventSubscriberInterface|string $eventSubscribers): mixed
```

**Parameters:**

| Parameter           | Type                                                                    | Description                                     |
|---------------------|-------------------------------------------------------------------------|-------------------------------------------------|
| `$eventSubscribers` | **\Symfony\Component\EventDispatcher\EventSubscriberInterface\|string** | Subscriber instances or subscriber class names. |

***

### getListenersForEvent

Yield listeners for the provided event.

```php
public getListenersForEvent(object $event): iterable<callable>
```

**Parameters:**

| Parameter | Type       | Description                             |
|-----------|------------|-----------------------------------------|
| `$event`  | **object** | event instance used for listener lookup |

**Return Value:**

listeners that accept the resolved event instance

***

### addSubscriber

Register a subscriber and index its declared listeners.

```php
public addSubscriber(\Symfony\Component\EventDispatcher\EventSubscriberInterface|string $eventSubscriber): void
```

Pass an instance for subscribers with constructor dependencies.

**Parameters:**

| Parameter          | Type                                                                    | Description                                  |
|--------------------|-------------------------------------------------------------------------|----------------------------------------------|
| `$eventSubscriber` | **\Symfony\Component\EventDispatcher\EventSubscriberInterface\|string** | subscriber instance or subscriber class name |

**Throws:**

when a nonempty subscriber class requires constructor arguments
- [`ArgumentCountError`](../../../ArgumentCountError)
thrown when the provided class name is not a Symfony event subscriber
- [`InvalidArgumentException`](../Exception/InvalidArgumentException)

***
