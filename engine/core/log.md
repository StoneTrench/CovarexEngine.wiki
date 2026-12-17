# log

```go
import "github.com/StoneTrench/CovarexEngine/engine/core/log"
```

## Index

- [func ArchivePrevious\(fsys fs.FS, logDir, name string\) error](<#ArchivePrevious>)
- [func CreateWriter\(fsys fs.FS, logDir, name string\) \(file io.WriteCloser, err error\)](<#CreateWriter>)
- [func InitDefault\(fsys fs.FS, logDir, name string\) error](<#InitDefault>)
- [type BracketHandler](<#BracketHandler>)
  - [func NewBracketHandler\(w io.Writer\) \*BracketHandler](<#NewBracketHandler>)
  - [func \(h \*BracketHandler\) Enabled\(\_ context.Context, l slog.Level\) bool](<#BracketHandler.Enabled>)
  - [func \(h \*BracketHandler\) Handle\(\_ context.Context, r slog.Record\) error](<#BracketHandler.Handle>)
  - [func \(h \*BracketHandler\) WithAttrs\(attrs \[\]slog.Attr\) slog.Handler](<#BracketHandler.WithAttrs>)
  - [func \(h \*BracketHandler\) WithGroup\(name string\) slog.Handler](<#BracketHandler.WithGroup>)


<a name="ArchivePrevious"></a>
## func [ArchivePrevious](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/log/logging.go#L45>)

```go
func ArchivePrevious(fsys fs.FS, logDir, name string) error
```

ArchivePrevious compresses the old log file \(name\), deletes it, and creates an archived log file.

<a name="CreateWriter"></a>
## func [CreateWriter](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/log/logging.go#L66>)

```go
func CreateWriter(fsys fs.FS, logDir, name string) (file io.WriteCloser, err error)
```

CreateWriter creates a new file with name, inside of logDir, and wraps it in a MultiWriter along with Stdout.

<a name="InitDefault"></a>
## func [InitDefault](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/log/logging.go#L90>)

```go
func InitDefault(fsys fs.FS, logDir, name string) error
```

InitDefault calls ArchivePrevious, then CreateWriter, after which it creates a new BracketHandler and sets it as the default slog logger.

<a name="BracketHandler"></a>
## type [BracketHandler](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/log/bracket_handler.go#L16-L20>)



```go
type BracketHandler struct {
    // contains filtered or unexported fields
}
```

<a name="NewBracketHandler"></a>
### func [NewBracketHandler](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/log/bracket_handler.go#L27>)

```go
func NewBracketHandler(w io.Writer) *BracketHandler
```



<a name="BracketHandler.Enabled"></a>
### func \(\*BracketHandler\) [Enabled](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/log/bracket_handler.go#L34>)

```go
func (h *BracketHandler) Enabled(_ context.Context, l slog.Level) bool
```



<a name="BracketHandler.Handle"></a>
### func \(\*BracketHandler\) [Handle](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/log/bracket_handler.go#L38>)

```go
func (h *BracketHandler) Handle(_ context.Context, r slog.Record) error
```



<a name="BracketHandler.WithAttrs"></a>
### func \(\*BracketHandler\) [WithAttrs](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/log/bracket_handler.go#L75>)

```go
func (h *BracketHandler) WithAttrs(attrs []slog.Attr) slog.Handler
```



<a name="BracketHandler.WithGroup"></a>
### func \(\*BracketHandler\) [WithGroup](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/log/bracket_handler.go#L79>)

```go
func (h *BracketHandler) WithGroup(name string) slog.Handler
```

