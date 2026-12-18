# resources

```go
import "github.com/StoneTrench/CovarexEngine/engine/resources"
```

## Index

- [Constants](<#constants>)
- [func IsNameInvalid\(name string\) bool](<#IsNameInvalid>)
- [func IsNameInvalidError\(name string\) error](<#IsNameInvalidError>)
- [func NameToIdentifier\(mod, name string\) \(string, error\)](<#NameToIdentifier>)
- [type Registry](<#Registry>)
  - [func \(r \*Registry\[T, I\]\) ApplyIdMap\(m \[\]string\) \(new\_map, new\_entries, missing\_entries \[\]string, err error\)](<#Registry[T, I].ApplyIdMap>)
  - [func \(r \*Registry\[T, I\]\) Freeze\(\) error](<#Registry[T, I].Freeze>)
  - [func \(r \*Registry\[T, I\]\) GetById\(id I\) \(T, error\)](<#Registry[T, I].GetById>)
  - [func \(r \*Registry\[T, I\]\) GetByIdentifier\(ident string\) \(T, error\)](<#Registry[T, I].GetByIdentifier>)
  - [func \(r \*Registry\[T, I\]\) GetId\(ident string\) \(I, error\)](<#Registry[T, I].GetId>)
  - [func \(r \*Registry\[T, I\]\) GetIdPanic\(ident string\) I](<#Registry[T, I].GetIdPanic>)
  - [func \(r \*Registry\[T, I\]\) GetIdentifier\(id I\) \(string, error\)](<#Registry[T, I].GetIdentifier>)
  - [func \(r \*Registry\[T, I\]\) GetVersion\(\) uint32](<#Registry[T, I].GetVersion>)
  - [func \(r \*Registry\[T, I\]\) Init\(name string\) \*Registry\[T, I\]](<#Registry[T, I].Init>)
  - [func \(r \*Registry\[T, I\]\) InvalidateIds\(\) error](<#Registry[T, I].InvalidateIds>)
  - [func \(r \*Registry\[T, I\]\) Iterate\(\) iter.Seq2\[string, T\]](<#Registry[T, I].Iterate>)
  - [func \(r \*Registry\[T, I\]\) Register\(mod string, name string, resource T\) \(string, error\)](<#Registry[T, I].Register>)
  - [func \(r \*Registry\[T, I\]\) RegisterPanic\(mod string, name string, resource T\) string](<#Registry[T, I].RegisterPanic>)
  - [func \(r \*Registry\[T, I\]\) Reset\(\) \*Registry\[T, I\]](<#Registry[T, I].Reset>)
- [type RegistryErr](<#RegistryErr>)
  - [func \(e \*RegistryErr\[T, I\]\) Error\(\) string](<#RegistryErr[T, I].Error>)
- [type ResourceError](<#ResourceError>)
  - [func \(e \*ResourceError\) Error\(\) string](<#ResourceError.Error>)


## Constants

<a name="REG_ERR_FROZEN"></a>

```go
const (
    REG_ERR_FROZEN     = "is already frozen, registration phase over"
    REG_ERR_NOT_FROZEN = "is not yet frozen, registration phase still underway"

    REG_ERR_INVALIDATED     = "entries have already been invalidated, waiting for new id map"
    REG_ERR_NOT_INVALIDATED = "entries have not been invalidated, cannot apply new id map"

    REG_ERR_EXIST_IDENT     = "entry with identifier %q already exists"
    REG_ERR_NOT_EXIST_IDENT = "entry with identifier %q does not exist"
    REG_ERR_NOT_EXIST_ID    = "entry with id %d does not exist"

    REG_ERR_DUPLICATE_MAPPING = "the identifier %q appears more than once in the mapping"
)
```

<a name="IsNameInvalid"></a>
## func [IsNameInvalid](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/main.go#L24>)

```go
func IsNameInvalid(name string) bool
```

IsNameInvalid is used to check the incoming names for validity.

A name can only contain \[a\-zA\-Z0\-9.\_\] and cant have a length of 0.

<a name="IsNameInvalidError"></a>
## func [IsNameInvalidError](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/main.go#L31>)

```go
func IsNameInvalidError(name string) error
```

IsNameInvalidError is used to check the incoming names for validity.

A name can only contain \[a\-zA\-Z0\-9.\_\] and cant have a length of 0.

<a name="NameToIdentifier"></a>
## func [NameToIdentifier](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/main.go#L43>)

```go
func NameToIdentifier(mod, name string) (string, error)
```

NameToIdentifier concatenates the two strings with a colon in between, returning a ResourceError if the names are not valid. See IsNameInvalidError.

<a name="Registry"></a>
## type [Registry](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/registry.go#L92-L106>)



```go
type Registry[T any, I constraints.Integer] struct {
    // contains filtered or unexported fields
}
```

<a name="Registry[T, I].ApplyIdMap"></a>
### func \(\*Registry\[T, I\]\) [ApplyIdMap](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/registry.go#L192>)

```go
func (r *Registry[T, I]) ApplyIdMap(m []string) (new_map, new_entries, missing_entries []string, err error)
```

ApplyIdMap applies the given m id\-\>identifier map, and sets the state to valid.

Let R be the set of things that have been registered.

Let M be the set of things in the mapping expects to have been registered.

Then R\*M' is the set of entries that were registered but have no mapping \(new entries\).

Then R'\*M is the set of entries that were not registered but have a mapping \(missing entries\).

<a name="Registry[T, I].Freeze"></a>
### func \(\*Registry\[T, I\]\) [Freeze](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/registry.go#L157>)

```go
func (r *Registry[T, I]) Freeze() error
```



<a name="Registry[T, I].GetById"></a>
### func \(\*Registry\[T, I\]\) [GetById](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/registry.go#L317>)

```go
func (r *Registry[T, I]) GetById(id I) (T, error)
```



<a name="Registry[T, I].GetByIdentifier"></a>
### func \(\*Registry\[T, I\]\) [GetByIdentifier](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/registry.go#L302>)

```go
func (r *Registry[T, I]) GetByIdentifier(ident string) (T, error)
```



<a name="Registry[T, I].GetId"></a>
### func \(\*Registry\[T, I\]\) [GetId](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/registry.go#L307>)

```go
func (r *Registry[T, I]) GetId(ident string) (I, error)
```



<a name="Registry[T, I].GetIdPanic"></a>
### func \(\*Registry\[T, I\]\) [GetIdPanic](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/registry.go#L322>)

```go
func (r *Registry[T, I]) GetIdPanic(ident string) I
```



<a name="Registry[T, I].GetIdentifier"></a>
### func \(\*Registry\[T, I\]\) [GetIdentifier](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/registry.go#L312>)

```go
func (r *Registry[T, I]) GetIdentifier(id I) (string, error)
```



<a name="Registry[T, I].GetVersion"></a>
### func \(\*Registry\[T, I\]\) [GetVersion](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/registry.go#L127>)

```go
func (r *Registry[T, I]) GetVersion() uint32
```



<a name="Registry[T, I].Init"></a>
### func \(\*Registry\[T, I\]\) [Init](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/registry.go#L109>)

```go
func (r *Registry[T, I]) Init(name string) *Registry[T, I]
```

Init doesnt lock the registry for reading or writing.

<a name="Registry[T, I].InvalidateIds"></a>
### func \(\*Registry\[T, I\]\) [InvalidateIds](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/registry.go#L167>)

```go
func (r *Registry[T, I]) InvalidateIds() error
```



<a name="Registry[T, I].Iterate"></a>
### func \(\*Registry\[T, I\]\) [Iterate](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/registry.go#L331>)

```go
func (r *Registry[T, I]) Iterate() iter.Seq2[string, T]
```

Iterate creates a snapshot of the registry and returns an iterator for it.

<a name="Registry[T, I].Register"></a>
### func \(\*Registry\[T, I\]\) [Register](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/registry.go#L133>)

```go
func (r *Registry[T, I]) Register(mod string, name string, resource T) (string, error)
```



<a name="Registry[T, I].RegisterPanic"></a>
### func \(\*Registry\[T, I\]\) [RegisterPanic](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/registry.go#L149>)

```go
func (r *Registry[T, I]) RegisterPanic(mod string, name string, resource T) string
```



<a name="Registry[T, I].Reset"></a>
### func \(\*Registry\[T, I\]\) [Reset](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/registry.go#L121>)

```go
func (r *Registry[T, I]) Reset() *Registry[T, I]
```

Reset calls init, but also locks the registry for writing.

<a name="RegistryErr"></a>
## type [RegistryErr](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/registry.go#L48-L55>)



```go
type RegistryErr[T any, I constraints.Integer] struct {
    RegName    string
    RegFrozen  bool
    RegValid   bool
    RegVersion uint32
    Ops        string
    Err        error
}
```

<a name="RegistryErr[T, I].Error"></a>
### func \(\*RegistryErr\[T, I\]\) [Error](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/registry.go#L57>)

```go
func (e *RegistryErr[T, I]) Error() string
```



<a name="ResourceError"></a>
## type [ResourceError](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/main.go#L9-L13>)



```go
type ResourceError struct {
    Ident string
    Op    string
    Err   error
}
```

<a name="ResourceError.Error"></a>
### func \(\*ResourceError\) [Error](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/main.go#L15>)

```go
func (e *ResourceError) Error() string
```

