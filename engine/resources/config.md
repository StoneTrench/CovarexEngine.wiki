# config

```go
import "github.com/StoneTrench/CovarexEngine/engine/resources/config"
```

## Index

- [type Config](<#Config>)
  - [func \(c \*Config\) FlushConfig\(fsys fs.FS\) error](<#Config.FlushConfig>)
  - [func \(c \*Config\) GetFloat\(key string\) \(float64, bool\)](<#Config.GetFloat>)
  - [func \(c \*Config\) GetInt\(key string\) \(int64, bool\)](<#Config.GetInt>)
  - [func \(c \*Config\) GetString\(key string\) \(string, bool\)](<#Config.GetString>)
  - [func \(c \*Config\) Init\(path string\) \*Config](<#Config.Init>)
  - [func \(c \*Config\) Open\(fs fs.FS\) error](<#Config.Open>)
  - [func \(c \*Config\) SetFloat\(key string, value float64\)](<#Config.SetFloat>)
  - [func \(c \*Config\) SetInt\(key string, value int64\)](<#Config.SetInt>)
  - [func \(c \*Config\) SetString\(key string, value string\)](<#Config.SetString>)


<a name="Config"></a>
## type [Config](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/config/config.go#L11-L16>)



```go
type Config struct {
    FilePath      string             `json:"-"`
    StringEntries map[string]string  `json:"string_entries"`
    IntEntries    map[string]int64   `json:"int_entries"`
    FloatEntries  map[string]float64 `json:"float_entries"`
}
```

<a name="Config.FlushConfig"></a>
### func \(\*Config\) [FlushConfig](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/config/config.go#L53>)

```go
func (c *Config) FlushConfig(fsys fs.FS) error
```



<a name="Config.GetFloat"></a>
### func \(\*Config\) [GetFloat](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/config/config.go#L72>)

```go
func (c *Config) GetFloat(key string) (float64, bool)
```



<a name="Config.GetInt"></a>
### func \(\*Config\) [GetInt](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/config/config.go#L68>)

```go
func (c *Config) GetInt(key string) (int64, bool)
```



<a name="Config.GetString"></a>
### func \(\*Config\) [GetString](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/config/config.go#L64>)

```go
func (c *Config) GetString(key string) (string, bool)
```



<a name="Config.Init"></a>
### func \(\*Config\) [Init](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/config/config.go#L18>)

```go
func (c *Config) Init(path string) *Config
```



<a name="Config.Open"></a>
### func \(\*Config\) [Open](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/config/config.go#L26>)

```go
func (c *Config) Open(fs fs.FS) error
```



<a name="Config.SetFloat"></a>
### func \(\*Config\) [SetFloat](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/config/config.go#L83>)

```go
func (c *Config) SetFloat(key string, value float64)
```



<a name="Config.SetInt"></a>
### func \(\*Config\) [SetInt](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/config/config.go#L80>)

```go
func (c *Config) SetInt(key string, value int64)
```



<a name="Config.SetString"></a>
### func \(\*Config\) [SetString](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/resources/config/config.go#L77>)

```go
func (c *Config) SetString(key string, value string)
```

