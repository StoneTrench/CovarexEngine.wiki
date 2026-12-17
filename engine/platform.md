# platform

```go
import "github.com/StoneTrench/CovarexEngine/engine/platform"
```

## Index

- [func GetApplicationLabel\(\) string](<#GetApplicationLabel>)
- [func GetBuilt\(\) time.Time](<#GetBuilt>)
- [func GetCommit\(\) string](<#GetCommit>)
- [func GetName\(\) string](<#GetName>)
- [func GetTag\(\) \*semver.Version](<#GetTag>)
- [func GetTarget\(\) string](<#GetTarget>)
- [func GetTargetArch\(\) string](<#GetTargetArch>)
- [func GetTargetOS\(\) string](<#GetTargetOS>)
- [type Mode](<#Mode>)
  - [func GetMode\(\) Mode](<#GetMode>)


<a name="GetApplicationLabel"></a>
## func [GetApplicationLabel](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/meta.go#L72>)

```go
func GetApplicationLabel() string
```



<a name="GetBuilt"></a>
## func [GetBuilt](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/meta.go#L56>)

```go
func GetBuilt() time.Time
```



<a name="GetCommit"></a>
## func [GetCommit](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/meta.go#L39>)

```go
func GetCommit() string
```



<a name="GetName"></a>
## func [GetName](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/meta.go#L29>)

```go
func GetName() string
```



<a name="GetTag"></a>
## func [GetTag](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/meta.go#L32>)

```go
func GetTag() *semver.Version
```



<a name="GetTarget"></a>
## func [GetTarget](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/meta.go#L63>)

```go
func GetTarget() string
```



<a name="GetTargetArch"></a>
## func [GetTargetArch](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/meta.go#L69>)

```go
func GetTargetArch() string
```



<a name="GetTargetOS"></a>
## func [GetTargetOS](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/meta.go#L66>)

```go
func GetTargetOS() string
```



<a name="Mode"></a>
## type [Mode](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/meta.go#L11>)



```go
type Mode uint8
```

<a name="MODE_UNKNOWN"></a>

```go
const (
    MODE_UNKNOWN Mode = iota

    MODE_RELEASE
    MODE_DEBUG
)
```

<a name="GetMode"></a>
### func [GetMode](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/meta.go#L42>)

```go
func GetMode() Mode
```

