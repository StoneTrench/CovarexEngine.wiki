# translate

```go
import "github.com/StoneTrench/CovarexEngine/engine/resources/translate"
```

Package translate has methods for a global translation map, to support multiple localizations in a project.

## Index

- [Variables](<#variables>)
- [func Append\(mapping map\[string\]string\) error](<#Append>)
- [func AppendFallback\(mapping map\[string\]string\) error](<#AppendFallback>)
- [func ClearAll\(\)](<#ClearAll>)
- [func Translate\(key string, args ...any\) \(text string, err error\)](<#Translate>)
- [func TranslateSlog\(key string, args ...any\) string](<#TranslateSlog>)


## Variables

<a name="ErrFallbackTranslation"></a>

```go
var (
    ErrFallbackTranslation = errors.New("fallback translation used")
    ErrMissingTranslation  = errors.New("missing translation")
    ErrConflictingId       = errors.New("id conflict, old id overwritten")
)
```

<a name="Append"></a>
## func [Append](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/translate/main.go#L61>)

```go
func Append(mapping map[string]string) error
```

Append adds the map \(id \-\> translation\) to the language\_map. If mapping contains a new translation for an id, the old one is overwritten.

<a name="AppendFallback"></a>
## func [AppendFallback](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/translate/main.go#L64>)

```go
func AppendFallback(mapping map[string]string) error
```



<a name="ClearAll"></a>
## func [ClearAll](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/translate/main.go#L69>)

```go
func ClearAll()
```

ClearAll clears the fallback map and the main map, after which everything has to be re\-appended.

<a name="Translate"></a>
## func [Translate](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/translate/main.go#L20>)

```go
func Translate(key string, args ...any) (text string, err error)
```

Translate tries to translate using the main map, and uses the fallback if it is missing, otherwise returns an error issue.

<a name="TranslateSlog"></a>
## func [TranslateSlog](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/translate/main.go#L31>)

```go
func TranslateSlog(key string, args ...any) string
```

TranslateSlog translates the key, and instead of returning any issues, just directly emits them using slog.