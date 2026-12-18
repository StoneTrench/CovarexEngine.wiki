# network

```go
import "github.com/StoneTrench/CovarexEngine/engine/systems/network"
```

## Index

- [Constants](<#constants>)
- [func HandleIncomingData\(t \*protocol.ReliableTransmitter, e \*EventSource\[NetworkEvent\]\)](<#HandleIncomingData>)
- [type Client](<#Client>)
  - [func StartClient\(ctx context.Context, address string\) \(\*Client, error\)](<#StartClient>)
  - [func \(s \*Client\) Close\(\)](<#Client.Close>)
- [type EventId](<#EventId>)
- [type EventSource](<#EventSource>)
- [type NetworkEvent](<#NetworkEvent>)
- [type PeerClient](<#PeerClient>)
- [type Server](<#Server>)
  - [func StartServer\(ctx context.Context, port uint16\) \(\*Server, error\)](<#StartServer>)
  - [func \(s \*Server\) Close\(\)](<#Server.Close>)


## Constants

<a name="MAX_RETRY_COUNT"></a>

```go
const MAX_RETRY_COUNT = 10
```

<a name="RELIABLE_RETRY_TIMEOUT"></a>

```go
const RELIABLE_RETRY_TIMEOUT = 2 * time.Second
```

<a name="TOO_OLD_TIMEOUT"></a>

```go
const TOO_OLD_TIMEOUT = 30 * time.Second
```

<a name="HandleIncomingData"></a>
## func [HandleIncomingData](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/networking.go#L28>)

```go
func HandleIncomingData(t *protocol.ReliableTransmitter, e *EventSource[NetworkEvent])
```



<a name="Client"></a>
## type [Client](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/client.go#L16-L25>)



```go
type Client struct {
    Transmitter *protocol.ReliableTransmitter

    PacketSource *EventSource[NetworkEvent]
    // contains filtered or unexported fields
}
```

<a name="StartClient"></a>
### func [StartClient](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/client.go#L27>)

```go
func StartClient(ctx context.Context, address string) (*Client, error)
```



<a name="Client.Close"></a>
### func \(\*Client\) [Close](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/client.go#L138>)

```go
func (s *Client) Close()
```



<a name="EventId"></a>
## type [EventId](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/networking.go#L11>)



```go
type EventId uint8
```

<a name="EventId_PeerConnected"></a>

```go
const (
    EventId_PeerConnected EventId = iota
    EventId_PacketReceived
)
```

<a name="EventSource"></a>
## type [EventSource](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/server.go#L15>)



```go
type EventSource[T any] = events.SignalSource[T]
```

<a name="NetworkEvent"></a>
## type [NetworkEvent](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/networking.go#L18-L22>)



```go
type NetworkEvent struct {
    Id     EventId
    Sender protocol.PeerId
    Data   []byte
}
```

<a name="PeerClient"></a>
## type [PeerClient](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/server.go#L212-L214>)



```go
type PeerClient struct {
    Transmitter *protocol.ReliableTransmitter
}
```

<a name="Server"></a>
## type [Server](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/server.go#L17-L27>)



```go
type Server struct {
    PacketSource *EventSource[NetworkEvent]
    // contains filtered or unexported fields
}
```

<a name="StartServer"></a>
### func [StartServer](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/server.go#L29>)

```go
func StartServer(ctx context.Context, port uint16) (*Server, error)
```



<a name="Server.Close"></a>
### func \(\*Server\) [Close](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/server.go#L58>)

```go
func (s *Server) Close()
```

