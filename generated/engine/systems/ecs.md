# ecs

```go
import "github.com/StoneTrench/CovarexEngine/engine/systems/ecs"
```

## Index

- [Variables](<#variables>)
- [type ComponentSet](<#ComponentSet>)
  - [func \(s \*ComponentSet\) CopyComponent\(e EntityRef, dst \[\]byte\) \(bool, error\)](<#ComponentSet.CopyComponent>)
  - [func \(s \*ComponentSet\) CopyComponentInternal\(dst EntityRef, src EntityRef\) \(bool, error\)](<#ComponentSet.CopyComponentInternal>)
  - [func \(s \*ComponentSet\) RemoveComponent\(e EntityRef\)](<#ComponentSet.RemoveComponent>)
  - [func \(s \*ComponentSet\) SetComponent\(e EntityRef, src \[\]byte\) error](<#ComponentSet.SetComponent>)
  - [func \(s \*ComponentSet\) TryResize\(e EntityRef\)](<#ComponentSet.TryResize>)
- [type EntityRef](<#EntityRef>)
- [type EntityWorld](<#EntityWorld>)
  - [func \(s \*EntityWorld\) CreateComponentSet\(name string, size csize\_t\) \*ComponentSet](<#EntityWorld.CreateComponentSet>)
  - [func \(s \*EntityWorld\) CreateEntity\(\) EntityRef](<#EntityWorld.CreateEntity>)
  - [func \(s \*EntityWorld\) DestroyEntity\(e EntityRef\)](<#EntityWorld.DestroyEntity>)
  - [func \(s \*EntityWorld\) Init\(\) \*EntityWorld](<#EntityWorld.Init>)
  - [func \(s \*EntityWorld\) IsFresh\(e EntityRef\) bool](<#EntityWorld.IsFresh>)


## Variables

<a name="ErrInvalidSize"></a>

```go
var (
    ErrInvalidSize      = errors.New("invalid component size")
    ErrInvalidEntityId  = errors.New("invalid entity id")
    ErrCapacityExceeded = errors.New("component set capacity exceeded")
    ErrInvalidState     = errors.New("invalid state")
)
```

<a name="ComponentSet"></a>
## type [ComponentSet](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/ecs/component.go#L25-L38>)

ComponentSet is a byte array, that stores the components as raw bytes, to allow for new component types at runtime.

```go
type ComponentSet struct {

    // Stride is the size of a single component
    Stride csize_t

    // 0 is a sentinel value, meaning there is no component attached
    EntityToComponent []id_t
    // there is no sentinel value
    ComponentToEntity []id_t

    // Components is the raw byte array representing the components
    Components []byte
    // contains filtered or unexported fields
}
```

<a name="ComponentSet.CopyComponent"></a>
### func \(\*ComponentSet\) [CopyComponent](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/ecs/component.go#L100>)

```go
func (s *ComponentSet) CopyComponent(e EntityRef, dst []byte) (bool, error)
```

CopyComponent copies the raw bytes of a component to the destination buffer.

<a name="ComponentSet.CopyComponentInternal"></a>
### func \(\*ComponentSet\) [CopyComponentInternal](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/ecs/component.go#L117>)

```go
func (s *ComponentSet) CopyComponentInternal(dst EntityRef, src EntityRef) (bool, error)
```

CopyComponentInternal copies the raw bytes of a component from one entity to the other inside the ComponentSet.

<a name="ComponentSet.RemoveComponent"></a>
### func \(\*ComponentSet\) [RemoveComponent](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/ecs/component.go#L135>)

```go
func (s *ComponentSet) RemoveComponent(e EntityRef)
```

RemoveComponent removes a component from the entity.

<a name="ComponentSet.SetComponent"></a>
### func \(\*ComponentSet\) [SetComponent](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/ecs/component.go#L65>)

```go
func (s *ComponentSet) SetComponent(e EntityRef, src []byte) error
```

SetComponent adds a new component to an entity, or overwrites an existing one on the entity.

<a name="ComponentSet.TryResize"></a>
### func \(\*ComponentSet\) [TryResize](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/ecs/component.go#L41>)

```go
func (s *ComponentSet) TryResize(e EntityRef)
```

TryResize resizes the set when a new entity is added.

<a name="EntityRef"></a>
## type [EntityRef](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/ecs/entity.go#L14-L20>)

EntityRef is a reference to an entity. Keeps track of the generation index from when the entity was created to check freshness.

```go
type EntityRef struct {
    // contains filtered or unexported fields
}
```

<a name="EntityWorld"></a>
## type [EntityWorld](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/ecs/entity.go#L25-L33>)

EntityWorld is the object that keeps track of entity ids, their generation counter, and the components.

Use it to create component sets and new entities.

```go
type EntityWorld struct {
    OpenSet    []id_t
    Generation []gen_t
    NextId     id_t

    ComponentSetNames map[string]int
    ComponentSets     []*ComponentSet
    // contains filtered or unexported fields
}
```

<a name="EntityWorld.CreateComponentSet"></a>
### func \(\*EntityWorld\) [CreateComponentSet](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/ecs/entity.go#L100>)

```go
func (s *EntityWorld) CreateComponentSet(name string, size csize_t) *ComponentSet
```

CreateComponentSet creates a component set, and automatically sizes it to fit every currently existing entity.

<a name="EntityWorld.CreateEntity"></a>
### func \(\*EntityWorld\) [CreateEntity](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/ecs/entity.go#L48>)

```go
func (s *EntityWorld) CreateEntity() EntityRef
```

CreateEntity creates a new entity, either from the open set or by making a new id, and returns the reference to it.

<a name="EntityWorld.DestroyEntity"></a>
### func \(\*EntityWorld\) [DestroyEntity](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/ecs/entity.go#L73>)

```go
func (s *EntityWorld) DestroyEntity(e EntityRef)
```

DestroyEntity destroys the entity, increments the global generation counter for it, and adds the id to the open set to be recycled.

<a name="EntityWorld.Init"></a>
### func \(\*EntityWorld\) [Init](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/ecs/entity.go#L36>)

```go
func (s *EntityWorld) Init() *EntityWorld
```

Init sets every field inside EntityWorld to a new default value.

<a name="EntityWorld.IsFresh"></a>
### func \(\*EntityWorld\) [IsFresh](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/ecs/entity.go#L90>)

```go
func (s *EntityWorld) IsFresh(e EntityRef) bool
```

IsFresh returns true if this entity still exists, and wasn't deleted.