# modding

```go
import "github.com/StoneTrench/CovarexEngine/engine/systems/modding"
```

Package modding has header loading and handling for guest modules, dependency resolution and host binding instantiation utilities.

## Index

- [func InstantiateHostModules\(ctx context.Context, rt wazero.Runtime, bindings \[\]HostBinding\) error](<#InstantiateHostModules>)
- [func ParseJsonHeader\(file\_json \[\]byte, out \*GuestModuleHeader\) error](<#ParseJsonHeader>)
- [func ParseJsonHeaderExtra\[T any\]\(file\_json \[\]byte, out \*GuestModuleHeader, out\_extra \*T\) error](<#ParseJsonHeaderExtra>)
- [type DependencyIssue](<#DependencyIssue>)
  - [func CheckForHeaderIssues\(coll HeaderCollection\) \[\]DependencyIssue](<#CheckForHeaderIssues>)
  - [func \(e \*DependencyIssue\) Error\(\) string](<#DependencyIssue.Error>)
- [type DependencySeverity](<#DependencySeverity>)
- [type GuestModuleHeader](<#GuestModuleHeader>)
- [type HeaderCollection](<#HeaderCollection>)
  - [func \(h \*HeaderCollection\) Add\(gst \*GuestModuleHeader\)](<#HeaderCollection.Add>)
  - [func \(h \*HeaderCollection\) FindIndex\(module\_id string\) \(int, error\)](<#HeaderCollection.FindIndex>)
  - [func \(h \*HeaderCollection\) Init\(\) \*HeaderCollection](<#HeaderCollection.Init>)
- [type HostBinding](<#HostBinding>)
- [type HostModuleBuilder](<#HostModuleBuilder>)


<a name="InstantiateHostModules"></a>
## func [InstantiateHostModules](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/host.go#L32>)

```go
func InstantiateHostModules(ctx context.Context, rt wazero.Runtime, bindings []HostBinding) error
```

InstantiateHostModules instantiates new host modules and registers each binding to the correct one.

<a name="ParseJsonHeader"></a>
## func [ParseJsonHeader](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/header.go#L129>)

```go
func ParseJsonHeader(file_json []byte, out *GuestModuleHeader) error
```



<a name="ParseJsonHeaderExtra"></a>
## func [ParseJsonHeaderExtra](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/header.go#L99>)

```go
func ParseJsonHeaderExtra[T any](file_json []byte, out *GuestModuleHeader, out_extra *T) error
```



<a name="DependencyIssue"></a>
## type [DependencyIssue](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/depends.go#L19-L25>)



```go
type DependencyIssue struct {
    ModuleId string
    TargetId string
    Op       string
    Message  string
    Severity DependencySeverity
}
```

<a name="CheckForHeaderIssues"></a>
### func [CheckForHeaderIssues](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/depends.go#L153>)

```go
func CheckForHeaderIssues(coll HeaderCollection) []DependencyIssue
```

CheckForHeaderIssues analyzes the guest module list, and returns a list of dependency issues that it finds.

<a name="DependencyIssue.Error"></a>
### func \(\*DependencyIssue\) [Error](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/depends.go#L27>)

```go
func (e *DependencyIssue) Error() string
```



<a name="DependencySeverity"></a>
## type [DependencySeverity](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/depends.go#L11>)



```go
type DependencySeverity uint8
```

<a name="DependencySeverity_Info"></a>

```go
const (
    DependencySeverity_Info DependencySeverity = iota
    DependencySeverity_Warning
    DependencySeverity_Error
)
```

<a name="GuestModuleHeader"></a>
## type [GuestModuleHeader](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/header.go#L56-L82>)



```go
type GuestModuleHeader struct {
    // ModuleId should never change for a module
    ModuleId string
    Version  *semver.Version

    // Links
    Links map[string]string

    Compat struct {
        GameVersion semver.Constraints

        Depends    map[string]semver.Constraints // error when missing
        Recommends map[string]semver.Constraints // warning when missing
        Suggests   map[string]semver.Constraints // info when missing
        Conflicts  map[string]semver.Constraints // warning when exists
        Breaks     map[string]semver.Constraints // error when exists

        LoadAfter  []string
        LoadBefore []string
    }
}
```

<a name="HeaderCollection"></a>
## type [HeaderCollection](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/header.go#L11-L14>)



```go
type HeaderCollection struct {
    Headers []*GuestModuleHeader
    IdMap   map[string]int
}
```

<a name="HeaderCollection.Add"></a>
### func \(\*HeaderCollection\) [Add](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/header.go#L22>)

```go
func (h *HeaderCollection) Add(gst *GuestModuleHeader)
```



<a name="HeaderCollection.FindIndex"></a>
### func \(\*HeaderCollection\) [FindIndex](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/header.go#L27>)

```go
func (h *HeaderCollection) FindIndex(module_id string) (int, error)
```



<a name="HeaderCollection.Init"></a>
### func \(\*HeaderCollection\) [Init](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/header.go#L16>)

```go
func (h *HeaderCollection) Init() *HeaderCollection
```



<a name="HostBinding"></a>
## type [HostBinding](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/host.go#L25-L29>)



```go
type HostBinding = struct {
    Module string
    Name   string
    Method any
}
```

<a name="HostModuleBuilder"></a>
## type [HostModuleBuilder](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/modding/host.go#L19-L23>)

HostModuleBuilder registers functions inside the runtime.

When a GuestInstance calls a host function, the go function is called.

There's not really a need to make more than one Runtime.

```go
type HostModuleBuilder struct {
    // contains filtered or unexported fields
}
```