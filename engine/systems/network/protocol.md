# protocol

```go
import "github.com/StoneTrench/CovarexEngine/engine/systems/network/protocol"
```

## Index

- [Constants](<#constants>)
- [func GetUint\[T \~uint8 | \~uint16 | \~uint32 | \~uint64\]\(b \[\]byte, offset int\) \(T, int\)](<#GetUint>)
- [func ListenForPayload\(ctx context.Context, conn net.PacketConn\) \<\-chan ListenForPayload\_Result](<#ListenForPayload>)
- [func NewPacket\_WithHeader\(peer\_id PeerId, payload \[\]byte\) \(\[\]byte, error\)](<#NewPacket_WithHeader>)
- [func NewPacket\_WithHeader\_Truncate\(peer\_id PeerId, payload \[\]byte\) \[\]byte](<#NewPacket_WithHeader_Truncate>)
- [func NewPackets\_WithHeaders\(local\_peer\_id PeerId, payloads \[\]\[\]byte\) \(\[\]\[\]byte, error\)](<#NewPackets_WithHeaders>)
- [func NewPackets\_WithReliableHeaders\(local\_peer\_id PeerId, payloads \[\]\[\]byte, reliable\_seq SeqNum\) \(\[\]\[\]byte, error\)](<#NewPackets_WithReliableHeaders>)
- [func NewPayloadControl\_Ack\(seqnum SeqNum\) \(payload \[\]byte\)](<#NewPayloadControl_Ack>)
- [func NewPayloadControl\_Disconnect\(\) \(payload \[\]byte\)](<#NewPayloadControl_Disconnect>)
- [func NewPayloadControl\_Ping\(\) \(payload \[\]byte\)](<#NewPayloadControl_Ping>)
- [func NewPayloadControl\_SetPeerId\(peer\_id PeerId\) \(payload \[\]byte\)](<#NewPayloadControl_SetPeerId>)
- [func NewPayloadOriginal\(small\_data \[\]byte\) \(payload \[\]byte\)](<#NewPayloadOriginal>)
- [func NewPayloadReliable\(small\_data \[\]byte, seqnum SeqNum\) \(payload \[\]byte\)](<#NewPayloadReliable>)
- [func NewPayloadSplit\(large\_data \[\]byte, seqnum SeqNum, data\_size\_limit int\) \(payloads \[\]\[\]byte\)](<#NewPayloadSplit>)
- [func NewPayloadSplit\_Single\(data \[\]byte, seqnum SeqNum, chunk\_count ChunkCount, chunk\_index ChunkIndex\) \(payload \[\]byte\)](<#NewPayloadSplit_Single>)
- [func PutUint\[T \~uint8 | \~uint16 | \~uint32 | \~uint64\]\(b \[\]byte, offset int, value T\) int](<#PutUint>)
- [type ChunkCount](<#ChunkCount>)
- [type ChunkIndex](<#ChunkIndex>)
- [type ControlType](<#ControlType>)
- [type ListenForPayload\_Result](<#ListenForPayload_Result>)
- [type PayloadType](<#PayloadType>)
- [type PeerId](<#PeerId>)
  - [func ParsePacket\_WithHeader\(buf \[\]byte\) \(peer\_id PeerId, payload \[\]byte, ok bool\)](<#ParsePacket_WithHeader>)
- [type ReceivedReliablePacket](<#ReceivedReliablePacket>)
- [type ReceivedSplitPackets](<#ReceivedSplitPackets>)
- [type ReliableTransmitter](<#ReliableTransmitter>)
  - [func CreateReliableTransmitter\(connection net.PacketConn, remote\_address net.Addr, local\_peer\_id PeerId, remote\_peer\_id PeerId, retry\_timeout time.Duration, max\_retry\_count int, packet\_too\_old\_age time.Duration\) \*ReliableTransmitter](<#CreateReliableTransmitter>)
  - [func \(r \*ReliableTransmitter\) Disconnect\(\)](<#ReliableTransmitter.Disconnect>)
  - [func \(r \*ReliableTransmitter\) HandlePacket\(payload \[\]byte, addr net.Addr, remote\_peer\_id PeerId\) error](<#ReliableTransmitter.HandlePacket>)
  - [func \(r \*ReliableTransmitter\) RemoveOldPackets\(\)](<#ReliableTransmitter.RemoveOldPackets>)
  - [func \(r \*ReliableTransmitter\) RemoveOldSplitPackets\(\)](<#ReliableTransmitter.RemoveOldSplitPackets>)
  - [func \(r \*ReliableTransmitter\) SendPayload\(payload \[\]byte, reliable bool\) error](<#ReliableTransmitter.SendPayload>)
  - [func \(r \*ReliableTransmitter\) UpdateSentReliablePackets\(\) error](<#ReliableTransmitter.UpdateSentReliablePackets>)
- [type SentReliablePacket](<#SentReliablePacket>)
- [type SeqNum](<#SeqNum>)
- [type VirtualConnection](<#VirtualConnection>)
  - [func NewConn\(r \*VirtualRouter, addr net.Addr\) \(\*VirtualConnection, error\)](<#NewConn>)
  - [func \(c \*VirtualConnection\) Close\(\) error](<#VirtualConnection.Close>)
  - [func \(c \*VirtualConnection\) LocalAddr\(\) net.Addr](<#VirtualConnection.LocalAddr>)
  - [func \(c \*VirtualConnection\) ReadFrom\(buf \[\]byte\) \(int, net.Addr, error\)](<#VirtualConnection.ReadFrom>)
  - [func \(c \*VirtualConnection\) SetDeadline\(t time.Time\) error](<#VirtualConnection.SetDeadline>)
  - [func \(c \*VirtualConnection\) SetReadDeadline\(t time.Time\) error](<#VirtualConnection.SetReadDeadline>)
  - [func \(c \*VirtualConnection\) SetWriteDeadline\(t time.Time\) error](<#VirtualConnection.SetWriteDeadline>)
  - [func \(c \*VirtualConnection\) WriteTo\(p \[\]byte, addr net.Addr\) \(int, error\)](<#VirtualConnection.WriteTo>)
- [type VirtualPacket](<#VirtualPacket>)
- [type VirtualRouter](<#VirtualRouter>)
  - [func NewRouter\(\) \*VirtualRouter](<#NewRouter>)
  - [func \(r \*VirtualRouter\) Close\(\) error](<#VirtualRouter.Close>)


## Constants

<a name="HEADER_SIZE"></a>

```go
const HEADER_SIZE = SIZEOF_PROTOCOL_ID + SIZEOF_PeerId
```

<a name="HEADER_SIZE_CONTROL"></a>

```go
const HEADER_SIZE_CONTROL = SIZEOF_PayloadType + SIZEOF_ControlType
```

<a name="HEADER_SIZE_ORIGINAL"></a>

```go
const HEADER_SIZE_ORIGINAL = SIZEOF_PayloadType
```

<a name="HEADER_SIZE_RELIABLE"></a>

```go
const HEADER_SIZE_RELIABLE = SIZEOF_PayloadType + SIZEOF_SequenceNumber
```

<a name="HEADER_SIZE_SPLIT"></a>

```go
const HEADER_SIZE_SPLIT = SIZEOF_PayloadType + SIZEOF_SequenceNumber + SIZEOF_ChunkCount + SIZEOF_ChunkIndex
```

<a name="MAX_CLIENTS_ON_SERVER"></a>

```go
const MAX_CLIENTS_ON_SERVER = int(PeerId_MAX - PeerId_MAX_STATIC)
```

<a name="NETWORK_PROTOCOL"></a>

```go
const NETWORK_PROTOCOL = "udp"
```

<a name="PACKET_SIZE"></a>

```go
const PACKET_SIZE = 1 << 9
```

<a name="PAYLOAD_SIZE_MAX"></a>

```go
const PAYLOAD_SIZE_MAX = PACKET_SIZE - HEADER_SIZE
```

<a name="PAYLOAD_SIZE_ORIGINAL"></a>

```go
const PAYLOAD_SIZE_ORIGINAL = PAYLOAD_SIZE_MAX - HEADER_SIZE_ORIGINAL
```

<a name="PAYLOAD_SIZE_RELIABLE_ORIGINAL"></a>

```go
const PAYLOAD_SIZE_RELIABLE_ORIGINAL = PAYLOAD_SIZE_ORIGINAL - HEADER_SIZE_RELIABLE
```

<a name="PAYLOAD_SIZE_RELIABLE_SPLIT"></a>

```go
const PAYLOAD_SIZE_RELIABLE_SPLIT = PAYLOAD_SIZE_SPLIT - HEADER_SIZE_RELIABLE
```

<a name="PAYLOAD_SIZE_SPLIT"></a>

```go
const PAYLOAD_SIZE_SPLIT = PAYLOAD_SIZE_MAX - HEADER_SIZE_SPLIT
```

<a name="PROTOCOL_ID"></a>

```go
const PROTOCOL_ID uint32 = 0x836414d1
```

<a name="PROTOCOL_VERSION"></a>PROTOCOL\_VERSION is incremented on breaking changes.

```go
const PROTOCOL_VERSION = 0
```

<a name="SIZEOF_ChunkCount"></a>

```go
const SIZEOF_ChunkCount = int(unsafe.Sizeof(ChunkCount(0)))
```

<a name="SIZEOF_ChunkIndex"></a>

```go
const SIZEOF_ChunkIndex = int(unsafe.Sizeof(ChunkIndex(0)))
```

<a name="SIZEOF_ControlType"></a>

```go
const SIZEOF_ControlType = int(unsafe.Sizeof(ControlType(0)))
```

<a name="SIZEOF_PROTOCOL_ID"></a>

```go
const SIZEOF_PROTOCOL_ID = int(unsafe.Sizeof(PROTOCOL_ID))
```

<a name="SIZEOF_PayloadType"></a>

```go
const SIZEOF_PayloadType = int(unsafe.Sizeof(PayloadType(0)))
```

<a name="SIZEOF_PeerId"></a>

```go
const SIZEOF_PeerId = int(unsafe.Sizeof(PeerId(0)))
```

<a name="SIZEOF_SequenceNumber"></a>

```go
const SIZEOF_SequenceNumber = int(unsafe.Sizeof(SeqNum(0)))
```

<a name="GetUint"></a>
## func [GetUint](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/protocol.go#L82>)

```go
func GetUint[T ~uint8 | ~uint16 | ~uint32 | ~uint64](b []byte, offset int) (T, int)
```



<a name="ListenForPayload"></a>
## func [ListenForPayload](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/transmitter.go#L37>)

```go
func ListenForPayload(ctx context.Context, conn net.PacketConn) <-chan ListenForPayload_Result
```



<a name="NewPacket_WithHeader"></a>
## func [NewPacket\\\_WithHeader](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/protocol.go#L30>)

```go
func NewPacket_WithHeader(peer_id PeerId, payload []byte) ([]byte, error)
```



<a name="NewPacket_WithHeader_Truncate"></a>
## func [NewPacket\\\_WithHeader\\\_Truncate](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/protocol.go#L38>)

```go
func NewPacket_WithHeader_Truncate(peer_id PeerId, payload []byte) []byte
```



<a name="NewPackets_WithHeaders"></a>
## func [NewPackets\\\_WithHeaders](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/protocol.go#L117>)

```go
func NewPackets_WithHeaders(local_peer_id PeerId, payloads [][]byte) ([][]byte, error)
```



<a name="NewPackets_WithReliableHeaders"></a>
## func [NewPackets\\\_WithReliableHeaders](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/protocol.go#L128>)

```go
func NewPackets_WithReliableHeaders(local_peer_id PeerId, payloads [][]byte, reliable_seq SeqNum) ([][]byte, error)
```



<a name="NewPayloadControl_Ack"></a>
## func [NewPayloadControl\\\_Ack](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/payloads.go#L13>)

```go
func NewPayloadControl_Ack(seqnum SeqNum) (payload []byte)
```



<a name="NewPayloadControl_Disconnect"></a>
## func [NewPayloadControl\\\_Disconnect](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/payloads.go#L32>)

```go
func NewPayloadControl_Disconnect() (payload []byte)
```



<a name="NewPayloadControl_Ping"></a>
## func [NewPayloadControl\\\_Ping](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/payloads.go#L23>)

```go
func NewPayloadControl_Ping() (payload []byte)
```



<a name="NewPayloadControl_SetPeerId"></a>
## func [NewPayloadControl\\\_SetPeerId](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/payloads.go#L3>)

```go
func NewPayloadControl_SetPeerId(peer_id PeerId) (payload []byte)
```



<a name="NewPayloadOriginal"></a>
## func [NewPayloadOriginal](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/payloads.go#L41>)

```go
func NewPayloadOriginal(small_data []byte) (payload []byte)
```



<a name="NewPayloadReliable"></a>
## func [NewPayloadReliable](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/payloads.go#L52>)

```go
func NewPayloadReliable(small_data []byte, seqnum SeqNum) (payload []byte)
```

NewPayloadReliable attaches a reliable header to the payload, this commands the receiver to reply with an ACK payload.

The seqnum parameter is used to maintain ordering of received packets.

<a name="NewPayloadSplit"></a>
## func [NewPayloadSplit](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/payloads.go#L82>)

```go
func NewPayloadSplit(large_data []byte, seqnum SeqNum, data_size_limit int) (payloads [][]byte)
```

NewPayloadSplit splits large\_data into smaller chunks and returns a list of payloads which can be reconstructed by the receiver.

The seqnum of a split payload is different from the seqnum of a reliable packet. Here it's used to determine which chunk belongs to which data.

<a name="NewPayloadSplit_Single"></a>
## func [NewPayloadSplit\\\_Single](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/payloads.go#L65>)

```go
func NewPayloadSplit_Single(data []byte, seqnum SeqNum, chunk_count ChunkCount, chunk_index ChunkIndex) (payload []byte)
```

NewPayloadSplit\_Single creates a single split packet. Helper function for CreatePayloadSplit.

<a name="PutUint"></a>
## func [PutUint](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/protocol.go#L48>)

```go
func PutUint[T ~uint8 | ~uint16 | ~uint32 | ~uint64](b []byte, offset int, value T) int
```



<a name="ChunkCount"></a>
## type [ChunkCount](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/payloads.go#L61>)



```go
type ChunkCount uint16
```

<a name="ChunkIndex"></a>
## type [ChunkIndex](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/payloads.go#L62>)



```go
type ChunkIndex uint16
```

<a name="ControlType"></a>
## type [ControlType](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/types.go#L38>)



```go
type ControlType uint8
```

<a name="ControlType_SET_PEER_ID"></a>

```go
const (
    ControlType_SET_PEER_ID ControlType = 0
    ControlType_ACK         ControlType = 1
    ControlType_PING        ControlType = 2 // keepalive empty control packet
    ControlType_DISCONNECT  ControlType = 3
)
```

<a name="ListenForPayload_Result"></a>
## type [ListenForPayload\\\_Result](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/transmitter.go#L29-L35>)



```go
type ListenForPayload_Result struct {
    Payload   []byte
    PeerId    PeerId
    Address   net.Addr
    ErrClosed error
    ErrFatal  error
}
```

<a name="PayloadType"></a>
## type [PayloadType](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/types.go#L29>)



```go
type PayloadType uint8
```

<a name="PayloadType_CONTROL"></a>

```go
const (
    PayloadType_CONTROL  PayloadType = 0
    PayloadType_ORIGINAL PayloadType = 1
    PayloadType_SPLIT    PayloadType = 2
    PayloadType_RELIABLE PayloadType = 3
)
```

<a name="PeerId"></a>
## type [PeerId](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/types.go#L9>)



```go
type PeerId uint32
```

<a name="PeerId_ConnectionRequest"></a>

```go
const (
    // This peer has no peer id yet.
    PeerId_ConnectionRequest PeerId = 0
    // Peer id of the server.
    PeerId_Server PeerId = 1
    // Largest peer id which may not be used.
    PeerId_MAX_STATIC PeerId = PeerId_Server
    // Next largest peer id which may be used after the ones which cannot be used.
    PeerId_MIN_ALLOWED PeerId = PeerId_MAX_STATIC + 1
    // Largest peer id which may be used.
    PeerId_MAX PeerId = (1 << (SIZEOF_PeerId * 8)) - 1
)
```

<a name="ParsePacket_WithHeader"></a>
### func [ParsePacket\\\_WithHeader](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/protocol.go#L19>)

```go
func ParsePacket_WithHeader(buf []byte) (peer_id PeerId, payload []byte, ok bool)
```

ParsePacket\_WithHeader returns ok as true if it parsed the packet, or false if it didn't parse any packet.

<a name="ReceivedReliablePacket"></a>
## type [ReceivedReliablePacket](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/transmitter.go#L18-L21>)



```go
type ReceivedReliablePacket struct {
    Payload  []byte
    Received time.Time
}
```

<a name="ReceivedSplitPackets"></a>
## type [ReceivedSplitPackets](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/transmitter.go#L22-L27>)



```go
type ReceivedSplitPackets struct {
    Data          [][]byte
    ChunkCount    ChunkCount
    ReceivedCount ChunkCount
    Received      time.Time
}
```

<a name="ReliableTransmitter"></a>
## type [ReliableTransmitter](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/transmitter.go#L100-L127>)



```go
type ReliableTransmitter struct {
    Conn             net.PacketConn
    RemoteAddress    net.Addr
    LocalIdentifier  PeerId
    RemoteIdentifier PeerId
    LastHeardFrom    time.Time

    RetryTimeout time.Duration
    PacketTooOld time.Duration
    MaxRetries   int

    Buffer_SentPackets map[SeqNum]*SentReliablePacket
    Next_ReliableSeq   SeqNum
    Next_SplitSeq      SeqNum

    NextExpected_ReliableSeq SeqNum
    Buffer_ReliablePackets   map[SeqNum]ReceivedReliablePacket
    Buffer_SplitPackets      map[SeqNum]*ReceivedSplitPackets
    ChanIncomingData         chan []byte
    // contains filtered or unexported fields
}
```

<a name="CreateReliableTransmitter"></a>
### func [CreateReliableTransmitter](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/transmitter.go#L129-L137>)

```go
func CreateReliableTransmitter(connection net.PacketConn, remote_address net.Addr, local_peer_id PeerId, remote_peer_id PeerId, retry_timeout time.Duration, max_retry_count int, packet_too_old_age time.Duration) *ReliableTransmitter
```



<a name="ReliableTransmitter.Disconnect"></a>
### func \(\*ReliableTransmitter\) [Disconnect](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/transmitter.go#L179>)

```go
func (r *ReliableTransmitter) Disconnect()
```

Sends a disconnection packet, and closes the transmitter, does not close the connection.

<a name="ReliableTransmitter.HandlePacket"></a>
### func \(\*ReliableTransmitter\) [HandlePacket](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/transmitter.go#L172>)

```go
func (r *ReliableTransmitter) HandlePacket(payload []byte, addr net.Addr, remote_peer_id PeerId) error
```

HandlePacket needs to receive the listened for payloads given by ListenForPayload.

<a name="ReliableTransmitter.RemoveOldPackets"></a>
### func \(\*ReliableTransmitter\) [RemoveOldPackets](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/transmitter.go#L194>)

```go
func (r *ReliableTransmitter) RemoveOldPackets()
```

RemoveOldPackets should be called on a timer.

<a name="ReliableTransmitter.RemoveOldSplitPackets"></a>
### func \(\*ReliableTransmitter\) [RemoveOldSplitPackets](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/transmitter.go#L201>)

```go
func (r *ReliableTransmitter) RemoveOldSplitPackets()
```

RemoveOldSplitPackets should be called on a timer.

<a name="ReliableTransmitter.SendPayload"></a>
### func \(\*ReliableTransmitter\) [SendPayload](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/transmitter.go#L165>)

```go
func (r *ReliableTransmitter) SendPayload(payload []byte, reliable bool) error
```

SendPayload just sends a payload without any guarantees.

<a name="ReliableTransmitter.UpdateSentReliablePackets"></a>
### func \(\*ReliableTransmitter\) [UpdateSentReliablePackets](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/transmitter.go#L187>)

```go
func (r *ReliableTransmitter) UpdateSentReliablePackets() error
```

UpdateSentReliablePackets should be called on a timer.

<a name="SentReliablePacket"></a>
## type [SentReliablePacket](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/transmitter.go#L13-L17>)



```go
type SentReliablePacket struct {
    SentData []byte
    Retries  int
    LastSent time.Time
}
```

<a name="SeqNum"></a>
## type [SeqNum](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/types.go#L24>)



```go
type SeqNum uint16
```

<a name="VirtualConnection"></a>
## type [VirtualConnection](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/testconn.go#L77-L86>)



```go
type VirtualConnection struct {
    ReadDeadline  time.Time
    WriteDeadline time.Time
    // contains filtered or unexported fields
}
```

<a name="NewConn"></a>
### func [NewConn](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/testconn.go#L88>)

```go
func NewConn(r *VirtualRouter, addr net.Addr) (*VirtualConnection, error)
```



<a name="VirtualConnection.Close"></a>
### func \(\*VirtualConnection\) [Close](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/testconn.go#L96>)

```go
func (c *VirtualConnection) Close() error
```



<a name="VirtualConnection.LocalAddr"></a>
### func \(\*VirtualConnection\) [LocalAddr](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/testconn.go#L108>)

```go
func (c *VirtualConnection) LocalAddr() net.Addr
```



<a name="VirtualConnection.ReadFrom"></a>
### func \(\*VirtualConnection\) [ReadFrom](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/testconn.go#L128>)

```go
func (c *VirtualConnection) ReadFrom(buf []byte) (int, net.Addr, error)
```



<a name="VirtualConnection.SetDeadline"></a>
### func \(\*VirtualConnection\) [SetDeadline](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/testconn.go#L109>)

```go
func (c *VirtualConnection) SetDeadline(t time.Time) error
```



<a name="VirtualConnection.SetReadDeadline"></a>
### func \(\*VirtualConnection\) [SetReadDeadline](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/testconn.go#L115>)

```go
func (c *VirtualConnection) SetReadDeadline(t time.Time) error
```



<a name="VirtualConnection.SetWriteDeadline"></a>
### func \(\*VirtualConnection\) [SetWriteDeadline](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/testconn.go#L121>)

```go
func (c *VirtualConnection) SetWriteDeadline(t time.Time) error
```



<a name="VirtualConnection.WriteTo"></a>
### func \(\*VirtualConnection\) [WriteTo](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/testconn.go#L163>)

```go
func (c *VirtualConnection) WriteTo(p []byte, addr net.Addr) (int, error)
```



<a name="VirtualPacket"></a>
## type [VirtualPacket](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/testconn.go#L11-L15>)



```go
type VirtualPacket struct {
    // contains filtered or unexported fields
}
```

<a name="VirtualRouter"></a>
## type [VirtualRouter](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/testconn.go#L17-L21>)



```go
type VirtualRouter struct {
    // contains filtered or unexported fields
}
```

<a name="NewRouter"></a>
### func [NewRouter](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/testconn.go#L23>)

```go
func NewRouter() *VirtualRouter
```



<a name="VirtualRouter.Close"></a>
### func \(\*VirtualRouter\) [Close](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/network/protocol/testconn.go#L61>)

```go
func (r *VirtualRouter) Close() error
```

