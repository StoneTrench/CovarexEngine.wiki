# events

```go
import "github.com/StoneTrench/CovarexEngine/engine/core/events"
```

Package events contains event system related things.

## Index

- [type Handler](<#Handler>)
- [type Signal](<#Signal>)
  - [func \(e \*Signal\[T\]\) Emit\(event T\)](<#Signal[T].Emit>)
  - [func \(e \*Signal\[T\]\) EmitAsync\(event T\)](<#Signal[T].EmitAsync>)
  - [func \(e \*Signal\[T\]\) Link\(child \*Signal\[T\]\) SubId](<#Signal[T].Link>)
  - [func \(e \*Signal\[T\]\) Subscribe\(fn Handler\[T\]\) SubId](<#Signal[T].Subscribe>)
  - [func \(e \*Signal\[T\]\) Unsub\(id SubId\)](<#Signal[T].Unsub>)
- [type SubId](<#SubId>)


<a name="Handler"></a>
## type [Handler](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/events/signal.go#L12>)

Handler is the function that gets called by the SignalSource when an event is emitted.

```go
type Handler[T any] func(e T)
```

<a name="Signal"></a>
## type [Signal](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/events/signal.go#L17-L27>)

Signal is an event handler that has subscriber functions that it calls when this event is emitted.

The default initializer for a signal is ready for use.

```go
type Signal[T any] struct {
    // contains filtered or unexported fields
}
```

<a name="Signal[T].Emit"></a>
### func \(\*Signal\[T\]\) [Emit](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/events/signal.go#L32>)

```go
func (e *Signal[T]) Emit(event T)
```

Emit calls all the subscribers with event.

It takes a snapshot of the handlers and calls them with the event. If a handler is unsubscribed after the snapshot is taken, but before they run, it will still run once.

<a name="Signal[T].EmitAsync"></a>
### func \(\*Signal\[T\]\) [EmitAsync](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/events/signal.go#L44>)

```go
func (e *Signal[T]) EmitAsync(event T)
```

EmitAsync calls Emit inside a goroutine.

<a name="Signal[T].Link"></a>
### func \(\*Signal\[T\]\) [Link](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/events/signal.go#L64>)

```go
func (e *Signal[T]) Link(child *Signal[T]) SubId
```

Link subscibes the entire child signal to this parent signal.

When the parent emits a signal, it also emits it though child. But when the child emits, it doesnt propagate up to the parent.

Make sure to not link the two signals in a circle, that will probably cause a stack overflow.

<a name="Signal[T].Subscribe"></a>
### func \(\*Signal\[T\]\) [Subscribe](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/events/signal.go#L49>)

```go
func (e *Signal[T]) Subscribe(fn Handler[T]) SubId
```

Subscribe adds a subscriber to the signal, and returns the corresponding subscriber id.

<a name="Signal[T].Unsub"></a>
### func \(\*Signal\[T\]\) [Unsub](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/events/signal.go#L73>)

```go
func (e *Signal[T]) Unsub(id SubId)
```

Unsub removes the subscribed handler. It uses swap\-remove, where it replaces the removed element with the last element and shrinks the handler array by 1.

If a handler is unsubscribed after the snapshot is taken, but before they run, it will still run once.

<a name="SubId"></a>
## type [SubId](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/events/signal.go#L9>)

SubId is the id of the callback listener handler thing.

```go
type SubId uint16
```