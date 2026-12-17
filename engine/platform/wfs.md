# wfs

```go
import "github.com/StoneTrench/CovarexEngine/engine/platform/wfs"
```

## Index

- [Variables](<#variables>)
- [func Mkdir\(fsys fs.FS, name string\) error](<#Mkdir>)
- [func MkdirAll\(fsys fs.FS, name string\) error](<#MkdirAll>)
- [func Remove\(fsys fs.FS, name string\) error](<#Remove>)
- [func WriteFile\(fsys fs.FS, name string, b \[\]byte\) error](<#WriteFile>)
- [type CreateFS](<#CreateFS>)
- [type File](<#File>)
  - [func Create\(fsys fs.FS, name string\) \(File, error\)](<#Create>)
- [type MkdirFS](<#MkdirFS>)
- [type MountedFS](<#MountedFS>)
  - [func NewCompositeFS\(\) \*MountedFS](<#NewCompositeFS>)
  - [func \(m \*MountedFS\) Create\(name string\) \(File, error\)](<#MountedFS.Create>)
  - [func \(m \*MountedFS\) FindMount\(name string\) \(fs.FS, string, error\)](<#MountedFS.FindMount>)
  - [func \(m \*MountedFS\) Mkdir\(name string\) error](<#MountedFS.Mkdir>)
  - [func \(m \*MountedFS\) Mount\(name string, fsys fs.FS\) error](<#MountedFS.Mount>)
  - [func \(m \*MountedFS\) Open\(name string\) \(fs.File, error\)](<#MountedFS.Open>)
  - [func \(m \*MountedFS\) ReadDir\(name string\) \(\[\]fs.DirEntry, error\)](<#MountedFS.ReadDir>)
  - [func \(m \*MountedFS\) ReadFile\(name string\) \(\[\]byte, error\)](<#MountedFS.ReadFile>)
  - [func \(m \*MountedFS\) Remove\(name string\) error](<#MountedFS.Remove>)
  - [func \(m \*MountedFS\) Stat\(name string\) \(fs.FileInfo, error\)](<#MountedFS.Stat>)
  - [func \(m \*MountedFS\) Sub\(name string\) \(fs.FS, error\)](<#MountedFS.Sub>)
  - [func \(m \*MountedFS\) WriteFile\(name string, b \[\]byte\) error](<#MountedFS.WriteFile>)
- [type OSFS](<#OSFS>)
  - [func NewOSFS\(root string\) \(\*OSFS, error\)](<#NewOSFS>)
  - [func \(o \*OSFS\) Close\(\) error](<#OSFS.Close>)
  - [func \(o \*OSFS\) Create\(name string\) \(File, error\)](<#OSFS.Create>)
  - [func \(o \*OSFS\) Mkdir\(name string\) error](<#OSFS.Mkdir>)
  - [func \(o \*OSFS\) Open\(name string\) \(fs.File, error\)](<#OSFS.Open>)
  - [func \(o \*OSFS\) ReadDir\(name string\) \(\[\]fs.DirEntry, error\)](<#OSFS.ReadDir>)
  - [func \(o \*OSFS\) ReadFile\(name string\) \(\[\]byte, error\)](<#OSFS.ReadFile>)
  - [func \(o \*OSFS\) Remove\(name string\) error](<#OSFS.Remove>)
  - [func \(o \*OSFS\) Stat\(name string\) \(fs.FileInfo, error\)](<#OSFS.Stat>)
  - [func \(o \*OSFS\) Sub\(name string\) \(fs.FS, error\)](<#OSFS.Sub>)
  - [func \(o \*OSFS\) SubOS\(name string\) \(\*OSFS, error\)](<#OSFS.SubOS>)
  - [func \(o \*OSFS\) WriteFile\(name string, b \[\]byte\) error](<#OSFS.WriteFile>)
- [type RemoveFS](<#RemoveFS>)
- [type WriteFileFS](<#WriteFileFS>)


## Variables

<a name="ErrIsADir"></a>

```go
var ErrIsADir = errors.New("is a directory")
```

<a name="ErrMountName"></a>

```go
var ErrMountName = errors.New("mount names must be single path elements")
```

<a name="ErrNotImplemented"></a>

```go
var ErrNotImplemented = errors.New("not implemented")
```

<a name="ErrNotRoot"></a>

```go
var ErrNotRoot = errors.New("only the root can close the filesystem")
```

<a name="Mkdir"></a>
## func [Mkdir](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/mkdir.go#L13>)

```go
func Mkdir(fsys fs.FS, name string) error
```



<a name="MkdirAll"></a>
## func [MkdirAll](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/mkdir.go#L20>)

```go
func MkdirAll(fsys fs.FS, name string) error
```



<a name="Remove"></a>
## func [Remove](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/remove.go#L12>)

```go
func Remove(fsys fs.FS, name string) error
```



<a name="WriteFile"></a>
## func [WriteFile](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/writefile.go#L12>)

```go
func WriteFile(fsys fs.FS, name string, b []byte) error
```



<a name="CreateFS"></a>
## type [CreateFS](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/create.go#L7-L10>)



```go
type CreateFS interface {
    fs.FS
    Create(name string) (File, error)
}
```

<a name="File"></a>
## type [File](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/file.go#L11-L14>)



```go
type File interface {
    fs.File
    io.Writer
}
```

<a name="Create"></a>
### func [Create](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/create.go#L12>)

```go
func Create(fsys fs.FS, name string) (File, error)
```



<a name="MkdirFS"></a>
## type [MkdirFS](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/mkdir.go#L8-L11>)



```go
type MkdirFS interface {
    fs.FS
    Mkdir(name string) error
}
```

<a name="MountedFS"></a>
## type [MountedFS](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/mounted.go#L31-L33>)



```go
type MountedFS struct {
    // contains filtered or unexported fields
}
```

<a name="NewCompositeFS"></a>
### func [NewCompositeFS](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/mounted.go#L48>)

```go
func NewCompositeFS() *MountedFS
```



<a name="MountedFS.Create"></a>
### func \(\*MountedFS\) [Create](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/mounted.go#L197>)

```go
func (m *MountedFS) Create(name string) (File, error)
```



<a name="MountedFS.FindMount"></a>
### func \(\*MountedFS\) [FindMount](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/mounted.go#L92>)

```go
func (m *MountedFS) FindMount(name string) (fs.FS, string, error)
```



<a name="MountedFS.Mkdir"></a>
### func \(\*MountedFS\) [Mkdir](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/mounted.go#L208>)

```go
func (m *MountedFS) Mkdir(name string) error
```



<a name="MountedFS.Mount"></a>
### func \(\*MountedFS\) [Mount](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/mounted.go#L85>)

```go
func (m *MountedFS) Mount(name string, fsys fs.FS) error
```



<a name="MountedFS.Open"></a>
### func \(\*MountedFS\) [Open](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/mounted.go#L109>)

```go
func (m *MountedFS) Open(name string) (fs.File, error)
```



<a name="MountedFS.ReadDir"></a>
### func \(\*MountedFS\) [ReadDir](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/mounted.go#L133>)

```go
func (m *MountedFS) ReadDir(name string) ([]fs.DirEntry, error)
```



<a name="MountedFS.ReadFile"></a>
### func \(\*MountedFS\) [ReadFile](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/mounted.go#L148>)

```go
func (m *MountedFS) ReadFile(name string) ([]byte, error)
```



<a name="MountedFS.Remove"></a>
### func \(\*MountedFS\) [Remove](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/mounted.go#L230>)

```go
func (m *MountedFS) Remove(name string) error
```



<a name="MountedFS.Stat"></a>
### func \(\*MountedFS\) [Stat](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/mounted.go#L163>)

```go
func (m *MountedFS) Stat(name string) (fs.FileInfo, error)
```



<a name="MountedFS.Sub"></a>
### func \(\*MountedFS\) [Sub](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/mounted.go#L178>)

```go
func (m *MountedFS) Sub(name string) (fs.FS, error)
```



<a name="MountedFS.WriteFile"></a>
### func \(\*MountedFS\) [WriteFile](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/mounted.go#L219>)

```go
func (m *MountedFS) WriteFile(name string, b []byte) error
```



<a name="OSFS"></a>
## type [OSFS](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/os.go#L13-L16>)



```go
type OSFS struct {
    // contains filtered or unexported fields
}
```

<a name="NewOSFS"></a>
### func [NewOSFS](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/os.go#L31>)

```go
func NewOSFS(root string) (*OSFS, error)
```



<a name="OSFS.Close"></a>
### func \(\*OSFS\) [Close](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/os.go#L45>)

```go
func (o *OSFS) Close() error
```



<a name="OSFS.Create"></a>
### func \(\*OSFS\) [Create](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/os.go#L107>)

```go
func (o *OSFS) Create(name string) (File, error)
```



<a name="OSFS.Mkdir"></a>
### func \(\*OSFS\) [Mkdir](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/os.go#L113>)

```go
func (o *OSFS) Mkdir(name string) error
```



<a name="OSFS.Open"></a>
### func \(\*OSFS\) [Open](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/os.go#L62>)

```go
func (o *OSFS) Open(name string) (fs.File, error)
```



<a name="OSFS.ReadDir"></a>
### func \(\*OSFS\) [ReadDir](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/os.go#L69>)

```go
func (o *OSFS) ReadDir(name string) ([]fs.DirEntry, error)
```



<a name="OSFS.ReadFile"></a>
### func \(\*OSFS\) [ReadFile](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/os.go#L75>)

```go
func (o *OSFS) ReadFile(name string) ([]byte, error)
```



<a name="OSFS.Remove"></a>
### func \(\*OSFS\) [Remove](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/os.go#L125>)

```go
func (o *OSFS) Remove(name string) error
```



<a name="OSFS.Stat"></a>
### func \(\*OSFS\) [Stat](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/os.go#L81>)

```go
func (o *OSFS) Stat(name string) (fs.FileInfo, error)
```



<a name="OSFS.Sub"></a>
### func \(\*OSFS\) [Sub](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/os.go#L87>)

```go
func (o *OSFS) Sub(name string) (fs.FS, error)
```



<a name="OSFS.SubOS"></a>
### func \(\*OSFS\) [SubOS](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/os.go#L90>)

```go
func (o *OSFS) SubOS(name string) (*OSFS, error)
```



<a name="OSFS.WriteFile"></a>
### func \(\*OSFS\) [WriteFile](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/os.go#L119>)

```go
func (o *OSFS) WriteFile(name string, b []byte) error
```



<a name="RemoveFS"></a>
## type [RemoveFS](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/remove.go#L7-L10>)



```go
type RemoveFS interface {
    fs.FS
    Remove(name string) error
}
```

<a name="WriteFileFS"></a>
## type [WriteFileFS](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/platform/wfs/writefile.go#L7-L10>)



```go
type WriteFileFS interface {
    fs.FS
    WriteFile(name string, b []byte) error
}
```