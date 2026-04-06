
This is an automatically generated documentation for **Fast-Forward PSR-14  Event Dispatcher is a simple and fast event dispatcher for PHP. It is designed to be lightweight and easy to use, while still providing all the features you need to build powerful applications.",**.

## Namespaces

### \FastForward\EventDispatcher

#### Classes

| Class                                                                      | Description                                                                    |
|----------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| [`EventDispatcher`](./classes/FastForward/EventDispatcher/EventDispatcher) | Dispatch events through PSR-14 listener providers and optional named wrappers. |

### \FastForward\EventDispatcher\Event

#### Classes

| Class                                                                  | Description                                                      |
|------------------------------------------------------------------------|------------------------------------------------------------------|
| [`ErrorEvent`](./classes/FastForward/EventDispatcher/Event/ErrorEvent) | Represent a listener failure as a dispatchable event.            |
| [`Event`](./classes/FastForward/EventDispatcher/Event/Event)           | Provide a generic Symfony-compatible stoppable event base class. |
| [`NamedEvent`](./classes/FastForward/EventDispatcher/Event/NamedEvent) | Wrap an event object with an explicit dispatch name.             |

#### Traits

| Trait                                                                                    | Description                                   |
|------------------------------------------------------------------------------------------|-----------------------------------------------|
| [`StoppableEventTrait`](./classes/FastForward/EventDispatcher/Event/StoppableEventTrait) | Store propagation state for stoppable events. |

### \FastForward\EventDispatcher\Exception

#### Classes

| Class                                                                                                  | Description                                                           |
|--------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| [`InvalidArgumentException`](./classes/FastForward/EventDispatcher/Exception/InvalidArgumentException) | Represent invalid arguments detected by the event dispatcher package. |
| [`RuntimeException`](./classes/FastForward/EventDispatcher/Exception/RuntimeException)                 | Represent runtime failures raised by the event dispatcher package.    |

### \FastForward\EventDispatcher\Listener

#### Classes

| Class                                                                                           | Description                                         |
|-------------------------------------------------------------------------------------------------|-----------------------------------------------------|
| [`LogErrorEventListener`](./classes/FastForward/EventDispatcher/Listener/LogErrorEventListener) | Log dispatcher error events through a PSR-3 logger. |

### \FastForward\EventDispatcher\ListenerProvider

#### Classes

| Class                                                                                                                       | Description                                                          |
|-----------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| [`EventSubscriberListenerProvider`](./classes/FastForward/EventDispatcher/ListenerProvider/EventSubscriberListenerProvider) | Adapt Symfony event subscribers to a PSR-14 listener provider.       |
| [`LogEventListenerProvider`](./classes/FastForward/EventDispatcher/ListenerProvider/LogEventListenerProvider)               | Log every dispatched object through a PSR-3 logger.                  |
| [`WildcardListenerProvider`](./classes/FastForward/EventDispatcher/ListenerProvider/WildcardListenerProvider)               | Expose an invokable wildcard listener as a PSR-14 listener provider. |

### \FastForward\EventDispatcher\ServiceProvider

#### Classes

| Class                                                                                                                    | Description                                                     |
|--------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| [`EventDispatcherServiceProvider`](./classes/FastForward/EventDispatcher/ServiceProvider/EventDispatcherServiceProvider) | Register the event-dispatcher services exposed by this package. |
