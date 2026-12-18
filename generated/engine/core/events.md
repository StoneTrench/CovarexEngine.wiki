# events

```go
import "github.com/StoneTrench/CovarexEngine/engine/core/events"
```

## Index

- [type SignalSource](<#SignalSource>)
  - [func NewSource\[T any\]\(\) \*SignalSource\[T\]](<#NewSource>)
  - [func \(e \*SignalSource\[T\]\) EmitDeferred\(event T\)](<#SignalSource[T].EmitDeferred>)
  - [func \(e \*SignalSource\[T\]\) EmitImmediate\(event T\) error](<#SignalSource[T].EmitImmediate>)
  - [func \(e \*SignalSource\[T\]\) Subscribe\(fn Subscriber\[T\]\) SubId](<#SignalSource[T].Subscribe>)
  - [func \(e \*SignalSource\[T\]\) Unsubscribe\(id SubId\)](<#SignalSource[T].Unsubscribe>)
- [type SubId](<#SubId>)
- [type Subscriber](<#Subscriber>)


<a name="SignalSource"></a>
## type [SignalSource](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/events/signal_source.go#L16-L20>)



```go
type SignalSource[T any] struct {
    // contains filtered or unexported fields
}
```

<a name="NewSource"></a>
### func [NewSource](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/events/signal_source.go#L22>)

```go
func NewSource[T any]() *SignalSource[T]
```



<a name="SignalSource[T].EmitDeferred"></a>
### func \(\*SignalSource\[T\]\) [EmitDeferred](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/events/signal_source.go#L47>)

```go
func (e *SignalSource[T]) EmitDeferred(event T)
```



<a name="SignalSource[T].EmitImmediate"></a>
### func \(\*SignalSource\[T\]\) [EmitImmediate](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/events/signal_source.go#L41>)

```go
func (e *SignalSource[T]) EmitImmediate(event T) error
```



<a name="SignalSource[T].Subscribe"></a>
### func \(\*SignalSource\[T\]\) [Subscribe](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/events/signal_source.go#L51>)

```go
func (e *SignalSource[T]) Subscribe(fn Subscriber[T]) SubId
```



<a name="SignalSource[T].Unsubscribe"></a>
### func \(\*SignalSource\[T\]\) [Unsubscribe](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/events/signal_source.go#L63>)

```go
func (e *SignalSource[T]) Unsubscribe(id SubId)
```



<a name="SubId"></a>
## type [SubId](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/events/signal_source.go#L8>)



```go
type SubId uint16
```

<a name="Subscriber"></a>
## type [Subscriber](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/events/signal_source.go#L9>)



```go
type Subscriber[T any] func(e T) error
```