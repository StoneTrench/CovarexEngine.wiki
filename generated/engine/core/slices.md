# slices

```go
import "github.com/StoneTrench/CovarexEngine/engine/core/slices"
```

Package slices contains utilities for manipulating slices that is missing from the standard library.

## Index

- [func ApplyOrdering\[T any\]\(s \[\]T, ordering \[\]int\)](<#ApplyOrdering>)


<a name="ApplyOrdering"></a>
## func [ApplyOrdering](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/slices/ordering.go#L6>)

```go
func ApplyOrdering[T any](s []T, ordering []int)
```

ApplyOrdering is a sorting utility that reorders an array in place using the given ordering.

```
ordering := old index -> new index
```