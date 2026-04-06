
Store propagation state for stoppable events.

***

* Full name: `\FastForward\EventDispatcher\Event\StoppableEventTrait`

## Methods

### isPropagationStopped

Determine whether propagation has been stopped.

```php
public isPropagationStopped(): bool
```

**Return Value:**

whether propagation is currently stopped

***
### stopPropagation

Stop further listener propagation for the current event.

```php
public stopPropagation(): void
```

***
