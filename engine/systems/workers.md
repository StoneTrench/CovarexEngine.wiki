# workers

```go
import "github.com/StoneTrench/CovarexEngine/engine/systems/workers"
```

## Index

- [Variables](<#variables>)
- [type Job](<#Job>)
- [type JobError](<#JobError>)
  - [func \(j \*JobError\) Error\(\) string](<#JobError.Error>)
- [type JobPanic](<#JobPanic>)
  - [func \(j \*JobPanic\) Error\(\) string](<#JobPanic.Error>)
- [type Pool](<#Pool>)
  - [func NewPool\(worker\_count uint, job\_queue\_size uint, timeout time.Duration, on\_error func\(error\)\) \*Pool](<#NewPool>)
  - [func \(p \*Pool\) Close\(\)](<#Pool.Close>)
  - [func \(p \*Pool\) CloseImmediate\(\)](<#Pool.CloseImmediate>)
  - [func \(p \*Pool\) Submit\(j Job\) error](<#Pool.Submit>)


## Variables

<a name="ErrNilJob"></a>

```go
var (
    ErrNilJob     = errors.New("a nil job was received")
    ErrPoolClosed = errors.New("the pool is closed")
)
```

<a name="Job"></a>
## type [Job](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/workers/pool.go#L15-L17>)



```go
type Job interface {
    Work(ctx context.Context, worker uint) error
}
```

<a name="JobError"></a>
## type [JobError](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/workers/error.go#L13-L15>)



```go
type JobError struct {
    Value error
}
```

<a name="JobError.Error"></a>
### func \(\*JobError\) [Error](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/workers/error.go#L17>)

```go
func (j *JobError) Error() string
```



<a name="JobPanic"></a>
## type [JobPanic](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/workers/error.go#L5-L7>)



```go
type JobPanic struct {
    Value any
}
```

<a name="JobPanic.Error"></a>
### func \(\*JobPanic\) [Error](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/workers/error.go#L9>)

```go
func (j *JobPanic) Error() string
```



<a name="Pool"></a>
## type [Pool](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/workers/pool.go#L19-L33>)



```go
type Pool struct {
    // contains filtered or unexported fields
}
```

<a name="NewPool"></a>
### func [NewPool](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/workers/pool.go#L44>)

```go
func NewPool(worker_count uint, job_queue_size uint, timeout time.Duration, on_error func(error)) *Pool
```

NewPool creates and initializes a new pool.

timeout \- when duration is 0, then there is no timeout, jobs get an unlimited amount of execution time.

on\_error \- if it is not nil, then workers will recover job panics, and emit them as error in the callback. This is not exactly thread safe, cause the goroutines call it directly. The callsite has a mutex lock, so that only one worker can call it at a time. This callback must not panic.

Workers exist until the pool is destroyed, and they are only created when the pool is created. Therefore their worker ids are stable.

<a name="Pool.Close"></a>
### func \(\*Pool\) [Close](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/workers/pool.go#L131>)

```go
func (p *Pool) Close()
```

Close is graceful synchronous shutdown, new jobs cannot be submitted, but existing jobs will get done. This will block the thread until all jobs finish.

<a name="Pool.CloseImmediate"></a>
### func \(\*Pool\) [CloseImmediate](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/workers/pool.go#L145>)

```go
func (p *Pool) CloseImmediate()
```

CloseImmediate shuts down the workers and pool immediately, any submissions underway fail, and any jobs in the queue get dropped. This will block the thread until all workers die.

<a name="Pool.Submit"></a>
### func \(\*Pool\) [Submit](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/systems/workers/pool.go#L107>)

```go
func (p *Pool) Submit(j Job) error
```

Submit submits a job to the queue.