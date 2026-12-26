# workers

```go
import "github.com/StoneTrench/CovarexEngine/engine/systems/workers"
```

Package workers has a worker pool for asyncronous tasks.

## Index

- [Variables](<#variables>)
- [type Job](<#Job>)
- [type Pool](<#Pool>)
  - [func NewPool\(parent context.Context, worker\_count uint, timeout time.Duration\) \*Pool](<#NewPool>)
  - [func \(p \*Pool\) Close\(\)](<#Pool.Close>)
  - [func \(p \*Pool\) CloseImmediate\(\)](<#Pool.CloseImmediate>)
  - [func \(p \*Pool\) Submit\(j Job\) error](<#Pool.Submit>)
  - [func \(p \*Pool\) TrySubmit\(j Job\) error](<#Pool.TrySubmit>)


## Variables

<a name="ErrNilJob"></a>

```go
var (
    ErrNilJob     = errors.New("a nil job was submitted")
    ErrPoolClosed = errors.New("the pool is closed")
    ErrQueueFull  = errors.New("the job queue is full")
)
```

<a name="Job"></a>
## type [Job](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/workers/pool.go#L25>)

Job is a function the workers execute.

If the job sends or receives any data through a channel, you must do it through a select case and include a case for the context.

Make sure to check if the context is done, otherwise the pool might not be able to close properly and keep the program open perpetually.

```go
type Job func(ctx context.Context, worker uint) error
```

<a name="Pool"></a>
## type [Pool](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/workers/pool.go#L27-L40>)



```go
type Pool struct {
    SignalError events.Signal[error]
    // contains filtered or unexported fields
}
```

<a name="NewPool"></a>
### func [NewPool](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/workers/pool.go#L47>)

```go
func NewPool(parent context.Context, worker_count uint, timeout time.Duration) *Pool
```

NewPool creates and initializes a new pool.

When timeout duration is 0, then there is no timeout, jobs get an unlimited amount of execution time.

Workers exist until the pool is destroyed, and they are only created when the pool is created. Therefore their worker ids are stable.

<a name="Pool.Close"></a>
### func \(\*Pool\) [Close](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/workers/pool.go#L152>)

```go
func (p *Pool) Close()
```

Close is graceful synchronous shutdown, new jobs cannot be submitted, but existing jobs will get done. This will block the thread until all jobs finish.

<a name="Pool.CloseImmediate"></a>
### func \(\*Pool\) [CloseImmediate](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/workers/pool.go#L164>)

```go
func (p *Pool) CloseImmediate()
```

CloseImmediate shuts down the workers and pool immediately, any jobs still in the queue get ignored. This will block the thread until all workers die.

<a name="Pool.Submit"></a>
### func \(\*Pool\) [Submit](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/workers/pool.go#L120>)

```go
func (p *Pool) Submit(j Job) error
```

Submit submits a job to the queue.

If the queue is full, blocks the thread until it can submit to the queue.

<a name="Pool.TrySubmit"></a>
### func \(\*Pool\) [TrySubmit](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/workers/pool.go#L136>)

```go
func (p *Pool) TrySubmit(j Job) error
```

TrySubmit submits a job to the queue.

If the queue is full, returns an error and doesnt block.