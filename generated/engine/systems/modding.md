# modding

```go
import "github.com/StoneTrench/CovarexEngine/engine/systems/modding"
```

Package modding has header loading and handling for guest modules, dependency resolution and host binding instantiation utilities.

## Index

- [Variables](<#variables>)
- [func InstantiateHostModules\(ctx context.Context, rt wazero.Runtime, bindings \[\]HostBinding\) error](<#InstantiateHostModules>)
- [func OrderModules\(coll HeaderCollection\) \(\[\]int, error\)](<#OrderModules>)
- [func ParseDependencies\(dst map\[string\]semver.Constraints, src map\[string\]string\) error](<#ParseDependencies>)
- [func ParseJsonHeader\(data\_json \[\]byte, out \*GuestModuleHeader\) error](<#ParseJsonHeader>)
- [func ParseJsonHeaderExtra\[T any\]\(data\_json \[\]byte, out \*GuestModuleHeader, out\_extra \*T\) error](<#ParseJsonHeaderExtra>)
- [type DependencyIssue](<#DependencyIssue>)
  - [func CheckForHeaderIssues\(coll HeaderCollection\) \[\]DependencyIssue](<#CheckForHeaderIssues>)
  - [func \(e \*DependencyIssue\) Error\(\) string](<#DependencyIssue.Error>)
- [type GuestModuleHeader](<#GuestModuleHeader>)
- [type HeaderCollection](<#HeaderCollection>)
  - [func \(h \*HeaderCollection\) Add\(gst GuestModuleHeader\) error](<#HeaderCollection.Add>)
  - [func \(h \*HeaderCollection\) FindIndex\(module\_id string\) \(int, error\)](<#HeaderCollection.FindIndex>)
  - [func \(h \*HeaderCollection\) Init\(\) \*HeaderCollection](<#HeaderCollection.Init>)
  - [func \(h \*HeaderCollection\) Len\(\) int](<#HeaderCollection.Len>)
- [type HostBinding](<#HostBinding>)
- [type IssueSeverity](<#IssueSeverity>)


## Variables

<a name="ErrModuleIdDuplicate"></a>

```go
var (
    // ErrModuleIdDuplicate is returned when a module header with an identical name already exists.
    ErrModuleIdDuplicate = errors.New("duplicate module id")
    // ErrModuleIdFailedToFind is when the module cannot be found.
    ErrModuleIdFailedToFind = errors.New("failed to find module")
)
```

<a name="ErrModuleConflictExists"></a>

```go
var (
    // ErrModuleConflictExists when a module exists but it shouldn't.
    ErrModuleConflictExists = errors.New("incompatible modules")
    // ErrModuleConflictExists when a module doesn't exist, but it should.
    ErrModuleRequiredMissing = errors.New("missing module")

    // ErrModuleShouldLoadAfter when the target module should load before this module, but doesn't.
    ErrModuleShouldLoadAfter = errors.New("this module should load after the target module")
    // ErrModuleShouldLoadBefore when the target module should load after this module, but doesn't
    ErrModuleShouldLoadBefore = errors.New("this module should load before the target module")

    // ErrGraphHasCycle when the modules cannot be sorted, because LoadBefore and LoadAfter created a cycle.
    ErrGraphHasCycle = errors.New("dependency loading order graph has at least one cycle")
    // ErrGraphSelfReferencial when a LoadAfter or LoadBefore contains the ModuleId.
    ErrGraphSelfReferencial = errors.New("module references itself in the load ordering")
)
```

<a name="InstantiateHostModules"></a>
## func [InstantiateHostModules](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/host.go#L25>)

```go
func InstantiateHostModules(ctx context.Context, rt wazero.Runtime, bindings []HostBinding) error
```

InstantiateHostModules instantiates new host modules and registers each binding to the correct one.

<a name="OrderModules"></a>
## func [OrderModules](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/depends.go#L215>)

```go
func OrderModules(coll HeaderCollection) ([]int, error)
```

OrderModules computes the correct order of the headers inside HeaderCollection based on the LoadBefore and LoadAfter lists of the headers. However it doesn't sort them.

If it finds a cycle, returns ErrGraphHasCycle. It still returns the ordering that it found.

It returns an ordering, which maps the current index of the header to the new index of the header. There is an ApplyOrdering utility function in core/slices that reorders and array using it.

<a name="ParseDependencies"></a>
## func [ParseDependencies](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/header.go#L82>)

```go
func ParseDependencies(dst map[string]semver.Constraints, src map[string]string) error
```

ParseDependencies converts the raw constraints per module into semver constraints.

```
map[ModuleId]ConstraintString -> map[ModuleId]Constraint
```

It also validates the ModuleIds to make sure they are valid Names. If src is nil, no error is returned.

<a name="ParseJsonHeader"></a>
## func [ParseJsonHeader](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/header.go#L141>)

```go
func ParseJsonHeader(data_json []byte, out *GuestModuleHeader) error
```

ParseJsonHeader just a shorthand for ParseJsonHeaderExtra without any extra data.

<a name="ParseJsonHeaderExtra"></a>
## func [ParseJsonHeaderExtra](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/header.go#L107>)

```go
func ParseJsonHeaderExtra[T any](data_json []byte, out *GuestModuleHeader, out_extra *T) error
```

ParseJsonHeaderExtra parses the header based on its schemaVersion, and tries to parse the extra data too. If out\_extra is nil, it will not try to parse any extra data.

Currently there's only schemaVersion: 1.

<a name="DependencyIssue"></a>
## type [DependencyIssue](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/depends.go#L39-L54>)

DependencyIssue implements the error interface, and is used to represent issues collected by the dependency resolver and similar systems.

```go
type DependencyIssue struct {
    // ModuleId is the unique identifier of the guest module that has the issue.
    ModuleId string

    // TargetId is the unique identifier of the guest module with which ModuleId has an issue with.
    TargetId string

    // Op is the kind of issue it has, the check that was failed.
    Op  string

    // Message is an explanation of the issue.
    Message error

    // Severity is the severity of the issue.
    Severity IssueSeverity
}
```

<a name="CheckForHeaderIssues"></a>
### func [CheckForHeaderIssues](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/depends.go#L197>)

```go
func CheckForHeaderIssues(coll HeaderCollection) []DependencyIssue
```

CheckForHeaderIssues analyzes the guest module list, and returns a list of dependency issues that it finds.

<a name="DependencyIssue.Error"></a>
### func \(\*DependencyIssue\) [Error](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/depends.go#L56>)

```go
func (e *DependencyIssue) Error() string
```



<a name="GuestModuleHeader"></a>
## type [GuestModuleHeader](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/header.go#L35-L74>)

GuestModuleHeader is the header of

```go
type GuestModuleHeader struct {
    // ModuleId is the unique identifier of the module. Between updates this should stay the same.
    // It is used to find the module, and is the name assigned to the guest wasm module.
    ModuleId string

    // Version is the version of the module. This is used for dependency resolution.
    Version *semver.Version

    // Links can contain links to source-code, an issues page, webpage of the developers etc.
    // Or other textual information.
    Links map[string]string

    // Compat contains constraints that the module list and the host.
    Compat struct {
        // HostVersion denotes which host version is required.
        HostVersion semver.Constraints

        // Depends throws an error when the key ModuleId is missing.
        Depends map[string]semver.Constraints
        // Recommends throws a warning when the key ModuleId is missing.
        Recommends map[string]semver.Constraints
        // Suggests prints info when the key ModuleId is missing.
        Suggests map[string]semver.Constraints
        // Conflicts throws a warning when the key ModuleId exists.
        Conflicts map[string]semver.Constraints
        // Breaks throws an error when the key ModuleId exists.
        Breaks map[string]semver.Constraints

        // LoadAfter means that this module should load after the given modules with the Ids, if these modules exist.
        // Your mod should load after the listed mod.
        // So the index of the listed mod should be smaller than your mod's index.
        // On the load order graph, these represent incoming edges.
        LoadAfter []string
        // LoadAfter means that this module should load before the given modules with the Ids, if these modules exist.
        // Your mod should load before the listed mod.
        // So the index of the listed mod should be greater than your mod's index.
        // On the load order graph, these represent outgoing edges.
        LoadBefore []string
    }
}
```

<a name="HeaderCollection"></a>
## type [HeaderCollection](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/collection.go#L15-L18>)



```go
type HeaderCollection struct {
    Headers []GuestModuleHeader
    IdMap   map[string]int
}
```

<a name="HeaderCollection.Add"></a>
### func \(\*HeaderCollection\) [Add](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/collection.go#L34>)

```go
func (h *HeaderCollection) Add(gst GuestModuleHeader) error
```

Add adds a new header to the map.

<a name="HeaderCollection.FindIndex"></a>
### func \(\*HeaderCollection\) [FindIndex](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/collection.go#L47>)

```go
func (h *HeaderCollection) FindIndex(module_id string) (int, error)
```

FindIndex finds the index of the module with the given id.

<a name="HeaderCollection.Init"></a>
### func \(\*HeaderCollection\) [Init](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/collection.go#L26>)

```go
func (h *HeaderCollection) Init() *HeaderCollection
```

Init initializes the header collections map.

<a name="HeaderCollection.Len"></a>
### func \(\*HeaderCollection\) [Len](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/collection.go#L21>)

```go
func (h *HeaderCollection) Len() int
```

Len returns the number of headers this collection contains.

<a name="HostBinding"></a>
## type [HostBinding](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/host.go#L13-L22>)

HostBinding is created by the host side functions generated by the wasm binding generator cli.

```go
type HostBinding = struct {
    // Module is the name of the host module this binding belongs to.
    Module string

    // Name is the name of the binding in wasm.
    Name string

    // Method is the wrapper function that calls the callback.
    Method any
}
```

<a name="IssueSeverity"></a>
## type [IssueSeverity](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/depends.go#L30>)

IssueSeverity is the severity level of the dependency issue.

```go
type IssueSeverity uint8
```

<a name="IssueSeverityInfo"></a>

```go
const (
    IssueSeverityInfo IssueSeverity = iota
    IssueSeverityWarning
    IssueSeverityError
)
```