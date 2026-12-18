# vec

```go
import "github.com/StoneTrench/CovarexEngine/engine/core/math/vector"
```

## Index

- [type Mat4x4](<#Mat4x4>)
  - [func CastMat4x4\[B, A math.Number\]\(v Mat4x4\[A\]\) Mat4x4\[B\]](<#CastMat4x4>)
  - [func InitMat4x4Diagonal\[T math.Number\]\(x, y, z, w T\) Mat4x4\[T\]](<#InitMat4x4Diagonal>)
  - [func InitMat4x4Identity\[T math.Number\]\(\) Mat4x4\[T\]](<#InitMat4x4Identity>)
  - [func InitMat4x4LookAt\[T math.Number\]\(eye, center, up Vec3\[T\]\) Mat4x4\[T\]](<#InitMat4x4LookAt>)
  - [func InitMat4x4Perspective\[T math.Number\]\(fovy, width, height, near, far float64\) Mat4x4\[T\]](<#InitMat4x4Perspective>)
  - [func InitMat4x4RotX\[T math.Number\]\(theta T\) Mat4x4\[T\]](<#InitMat4x4RotX>)
  - [func InitMat4x4RotY\[T math.Number\]\(theta T\) Mat4x4\[T\]](<#InitMat4x4RotY>)
  - [func InitMat4x4RotZ\[T math.Number\]\(theta T\) Mat4x4\[T\]](<#InitMat4x4RotZ>)
  - [func InitMat4x4Translation\[T math.Number\]\(x, y, z T\) Mat4x4\[T\]](<#InitMat4x4Translation>)
  - [func \(a Mat4x4\[T\]\) Add\(b Mat4x4\[T\]\) Mat4x4\[T\]](<#Mat4x4[T].Add>)
  - [func \(a Mat4x4\[T\]\) Divscale\(s T\) Mat4x4\[T\]](<#Mat4x4[T].Divscale>)
  - [func \(a Mat4x4\[T\]\) Get\(row, col int\) T](<#Mat4x4[T].Get>)
  - [func \(a Mat4x4\[T\]\) HTMInverse\(\) Mat4x4\[T\]](<#Mat4x4[T].HTMInverse>)
  - [func \(a Mat4x4\[T\]\) Mul\(b Mat4x4\[T\]\) Mat4x4\[T\]](<#Mat4x4[T].Mul>)
  - [func \(a Mat4x4\[T\]\) MulVec3\(v Vec3\[T\]\) Vec3\[T\]](<#Mat4x4[T].MulVec3>)
  - [func \(a Mat4x4\[T\]\) Scale\(s T\) Mat4x4\[T\]](<#Mat4x4[T].Scale>)
  - [func \(a Mat4x4\[T\]\) ToArray\(\) \[16\]T](<#Mat4x4[T].ToArray>)
  - [func \(a Mat4x4\[T\]\) ToSlice\(\) \[\]T](<#Mat4x4[T].ToSlice>)
  - [func \(a Mat4x4\[T\]\) Transpose\(\) Mat4x4\[T\]](<#Mat4x4[T].Transpose>)
  - [func \(a \*Mat4x4\[T\]\) Write\(row, col int, value T\)](<#Mat4x4[T].Write>)
- [type Quat](<#Quat>)
  - [func CastQuat\[B, A math.Number\]\(a Quat\[A\]\) Quat\[B\]](<#CastQuat>)
  - [func InitQuat\[T math.Number\]\(x, y, z, w T\) Quat\[T\]](<#InitQuat>)
  - [func InitQuatAngleAxis\[T math.Number\]\(angle, x, y, z T\) Quat\[T\]](<#InitQuatAngleAxis>)
  - [func InitQuatIdentity\[T math.Number\]\(\) Quat\[T\]](<#InitQuatIdentity>)
  - [func \(q Quat\[T\]\) Abs\(\) Quat\[T\]](<#Quat[T].Abs>)
  - [func \(q Quat\[T\]\) Add\(other Quat\[T\]\) Quat\[T\]](<#Quat[T].Add>)
  - [func \(q Quat\[T\]\) Ceil\(\) Quat\[T\]](<#Quat[T].Ceil>)
  - [func \(q Quat\[T\]\) Conjugate\(\) Quat\[T\]](<#Quat[T].Conjugate>)
  - [func \(q Quat\[T\]\) Distance\(other Quat\[T\]\) T](<#Quat[T].Distance>)
  - [func \(q Quat\[T\]\) Divscale\(s T\) Quat\[T\]](<#Quat[T].Divscale>)
  - [func \(q Quat\[T\]\) Dot\(o Quat\[T\]\) T](<#Quat[T].Dot>)
  - [func \(q Quat\[T\]\) Equals\(other Quat\[T\]\) bool](<#Quat[T].Equals>)
  - [func \(q Quat\[T\]\) Floor\(\) Quat\[T\]](<#Quat[T].Floor>)
  - [func \(q Quat\[T\]\) InnerProduct\(\) T](<#Quat[T].InnerProduct>)
  - [func \(q Quat\[T\]\) Length\(\) T](<#Quat[T].Length>)
  - [func \(q Quat\[T\]\) Manhattan\(other Quat\[T\]\) T](<#Quat[T].Manhattan>)
  - [func \(q Quat\[T\]\) Max\(other Quat\[T\]\) Quat\[T\]](<#Quat[T].Max>)
  - [func \(q Quat\[T\]\) Min\(other Quat\[T\]\) Quat\[T\]](<#Quat[T].Min>)
  - [func \(q Quat\[T\]\) Minmax\(other ...Quat\[T\]\) \(min, max Quat\[T\]\)](<#Quat[T].Minmax>)
  - [func \(q Quat\[T\]\) Mul\(o Quat\[T\]\) Quat\[T\]](<#Quat[T].Mul>)
  - [func \(q Quat\[T\]\) MulVec3\(v Vec3\[T\]\) Vec3\[T\]](<#Quat[T].MulVec3>)
  - [func \(q Quat\[T\]\) Negate\(\) Quat\[T\]](<#Quat[T].Negate>)
  - [func \(q Quat\[T\]\) Normalize\(\) Quat\[T\]](<#Quat[T].Normalize>)
  - [func \(q Quat\[T\]\) Offset\(x, y, z, w T\) Quat\[T\]](<#Quat[T].Offset>)
  - [func \(q Quat\[T\]\) Round\(\) Quat\[T\]](<#Quat[T].Round>)
  - [func \(q Quat\[T\]\) Scale\(s T\) Quat\[T\]](<#Quat[T].Scale>)
  - [func \(q Quat\[T\]\) Set\(x, y, z, w T\) Quat\[T\]](<#Quat[T].Set>)
  - [func \(q Quat\[T\]\) SetW\(w T\) Quat\[T\]](<#Quat[T].SetW>)
  - [func \(q Quat\[T\]\) SetX\(x T\) Quat\[T\]](<#Quat[T].SetX>)
  - [func \(q Quat\[T\]\) SetY\(y T\) Quat\[T\]](<#Quat[T].SetY>)
  - [func \(q Quat\[T\]\) SetZ\(z T\) Quat\[T\]](<#Quat[T].SetZ>)
  - [func \(q Quat\[T\]\) Sub\(other Quat\[T\]\) Quat\[T\]](<#Quat[T].Sub>)
  - [func \(q Quat\[T\]\) Sum\(\) T](<#Quat[T].Sum>)
  - [func \(q Quat\[T\]\) ToArray\(\) \[4\]T](<#Quat[T].ToArray>)
  - [func \(q Quat\[T\]\) ToMatrix\(\) Mat4x4\[T\]](<#Quat[T].ToMatrix>)
  - [func \(q Quat\[T\]\) ToSlice\(\) \[\]T](<#Quat[T].ToSlice>)
  - [func \(q Quat\[T\]\) Volume\(\) T](<#Quat[T].Volume>)
- [type Vec2](<#Vec2>)
  - [func CastVec2\[B, A math.Number\]\(v Vec2\[A\]\) Vec2\[B\]](<#CastVec2>)
  - [func InitVec2\[T math.Number\]\(x, y T\) Vec2\[T\]](<#InitVec2>)
  - [func InitVec2FromArray\[T math.Number\]\(slice \[2\]T\) Vec2\[T\]](<#InitVec2FromArray>)
  - [func InitVec2FromSlice\[T math.Number\]\(slice \[\]T\) Vec2\[T\]](<#InitVec2FromSlice>)
  - [func \(v Vec2\[T\]\) Abs\(\) Vec2\[T\]](<#Vec2[T].Abs>)
  - [func \(v Vec2\[T\]\) Add\(other Vec2\[T\]\) Vec2\[T\]](<#Vec2[T].Add>)
  - [func \(v Vec2\[T\]\) Ceil\(\) Vec2\[T\]](<#Vec2[T].Ceil>)
  - [func \(v Vec2\[T\]\) Cross\(other Vec2\[T\]\) T](<#Vec2[T].Cross>)
  - [func \(v Vec2\[T\]\) Distance\(other Vec2\[T\]\) T](<#Vec2[T].Distance>)
  - [func \(v Vec2\[T\]\) Divscale\(s T\) Vec2\[T\]](<#Vec2[T].Divscale>)
  - [func \(v Vec2\[T\]\) Dot\(other Vec2\[T\]\) T](<#Vec2[T].Dot>)
  - [func \(v Vec2\[T\]\) Equals\(other Vec2\[T\]\) bool](<#Vec2[T].Equals>)
  - [func \(v Vec2\[T\]\) Floor\(\) Vec2\[T\]](<#Vec2[T].Floor>)
  - [func \(v Vec2\[T\]\) InnerProduct\(\) T](<#Vec2[T].InnerProduct>)
  - [func \(v Vec2\[T\]\) Length\(\) T](<#Vec2[T].Length>)
  - [func \(v Vec2\[T\]\) Manhattan\(other Vec2\[T\]\) T](<#Vec2[T].Manhattan>)
  - [func \(v Vec2\[T\]\) Max\(other Vec2\[T\]\) Vec2\[T\]](<#Vec2[T].Max>)
  - [func \(v Vec2\[T\]\) Min\(other Vec2\[T\]\) Vec2\[T\]](<#Vec2[T].Min>)
  - [func \(v Vec2\[T\]\) Minmax\(other ...Vec2\[T\]\) \(min, max Vec2\[T\]\)](<#Vec2[T].Minmax>)
  - [func \(v Vec2\[T\]\) Negate\(\) Vec2\[T\]](<#Vec2[T].Negate>)
  - [func \(v Vec2\[T\]\) Normalize\(\) Vec2\[T\]](<#Vec2[T].Normalize>)
  - [func \(v Vec2\[T\]\) Offset\(x, y, z T\) Vec2\[T\]](<#Vec2[T].Offset>)
  - [func \(v Vec2\[T\]\) Round\(\) Vec2\[T\]](<#Vec2[T].Round>)
  - [func \(v Vec2\[T\]\) Scale\(s T\) Vec2\[T\]](<#Vec2[T].Scale>)
  - [func \(v Vec2\[T\]\) Set\(x, y T\) Vec2\[T\]](<#Vec2[T].Set>)
  - [func \(v Vec2\[T\]\) SetX\(x T\) Vec2\[T\]](<#Vec2[T].SetX>)
  - [func \(v Vec2\[T\]\) SetY\(y T\) Vec2\[T\]](<#Vec2[T].SetY>)
  - [func \(v Vec2\[T\]\) Sub\(other Vec2\[T\]\) Vec2\[T\]](<#Vec2[T].Sub>)
  - [func \(v Vec2\[T\]\) Sum\(\) T](<#Vec2[T].Sum>)
  - [func \(v Vec2\[T\]\) ToArray\(\) \[2\]T](<#Vec2[T].ToArray>)
  - [func \(v Vec2\[T\]\) ToSlice\(\) \[\]T](<#Vec2[T].ToSlice>)
  - [func \(v Vec2\[T\]\) Volume\(\) T](<#Vec2[T].Volume>)
- [type Vec3](<#Vec3>)
  - [func CastVec3\[B, A math.Number\]\(v Vec3\[A\]\) Vec3\[B\]](<#CastVec3>)
  - [func InitVec3\[T math.Number\]\(x, y, z T\) Vec3\[T\]](<#InitVec3>)
  - [func InitVec3FromArray\[T math.Number\]\(slice \[3\]T\) Vec3\[T\]](<#InitVec3FromArray>)
  - [func InitVec3FromSlice\[T math.Number\]\(slice \[\]T\) Vec3\[T\]](<#InitVec3FromSlice>)
  - [func \(v Vec3\[T\]\) Abs\(\) Vec3\[T\]](<#Vec3[T].Abs>)
  - [func \(v Vec3\[T\]\) Add\(other Vec3\[T\]\) Vec3\[T\]](<#Vec3[T].Add>)
  - [func \(v Vec3\[T\]\) Ceil\(\) Vec3\[T\]](<#Vec3[T].Ceil>)
  - [func \(v Vec3\[T\]\) Cross\(other Vec3\[T\]\) Vec3\[T\]](<#Vec3[T].Cross>)
  - [func \(v Vec3\[T\]\) Distance\(other Vec3\[T\]\) T](<#Vec3[T].Distance>)
  - [func \(v Vec3\[T\]\) Divscale\(s T\) Vec3\[T\]](<#Vec3[T].Divscale>)
  - [func \(v Vec3\[T\]\) Dot\(other Vec3\[T\]\) T](<#Vec3[T].Dot>)
  - [func \(v Vec3\[T\]\) Equals\(other Vec3\[T\]\) bool](<#Vec3[T].Equals>)
  - [func \(v Vec3\[T\]\) Floor\(\) Vec3\[T\]](<#Vec3[T].Floor>)
  - [func \(v Vec3\[T\]\) InnerProduct\(\) T](<#Vec3[T].InnerProduct>)
  - [func \(v Vec3\[T\]\) Length\(\) T](<#Vec3[T].Length>)
  - [func \(v Vec3\[T\]\) Manhattan\(other Vec3\[T\]\) T](<#Vec3[T].Manhattan>)
  - [func \(v Vec3\[T\]\) Max\(other Vec3\[T\]\) Vec3\[T\]](<#Vec3[T].Max>)
  - [func \(v Vec3\[T\]\) Min\(other Vec3\[T\]\) Vec3\[T\]](<#Vec3[T].Min>)
  - [func \(v Vec3\[T\]\) Minmax\(other ...Vec3\[T\]\) \(min, max Vec3\[T\]\)](<#Vec3[T].Minmax>)
  - [func \(v Vec3\[T\]\) Negate\(\) Vec3\[T\]](<#Vec3[T].Negate>)
  - [func \(v Vec3\[T\]\) Normalize\(\) Vec3\[T\]](<#Vec3[T].Normalize>)
  - [func \(v Vec3\[T\]\) Offset\(x, y, z T\) Vec3\[T\]](<#Vec3[T].Offset>)
  - [func \(v Vec3\[T\]\) Round\(\) Vec3\[T\]](<#Vec3[T].Round>)
  - [func \(v Vec3\[T\]\) Scale\(s T\) Vec3\[T\]](<#Vec3[T].Scale>)
  - [func \(v Vec3\[T\]\) Set\(x, y, z T\) Vec3\[T\]](<#Vec3[T].Set>)
  - [func \(v Vec3\[T\]\) SetX\(x T\) Vec3\[T\]](<#Vec3[T].SetX>)
  - [func \(v Vec3\[T\]\) SetY\(y T\) Vec3\[T\]](<#Vec3[T].SetY>)
  - [func \(v Vec3\[T\]\) SetZ\(z T\) Vec3\[T\]](<#Vec3[T].SetZ>)
  - [func \(v Vec3\[T\]\) Sub\(other Vec3\[T\]\) Vec3\[T\]](<#Vec3[T].Sub>)
  - [func \(v Vec3\[T\]\) Sum\(\) T](<#Vec3[T].Sum>)
  - [func \(v Vec3\[T\]\) ToArray\(\) \[3\]T](<#Vec3[T].ToArray>)
  - [func \(v Vec3\[T\]\) ToSlice\(\) \[\]T](<#Vec3[T].ToSlice>)
  - [func \(v Vec3\[T\]\) Volume\(\) T](<#Vec3[T].Volume>)


<a name="Mat4x4"></a>
## type [Mat4x4](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L9>)



```go
type Mat4x4[T math.Number] [16]T
```

<a name="CastMat4x4"></a>
### func [CastMat4x4](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L93>)

```go
func CastMat4x4[B, A math.Number](v Mat4x4[A]) Mat4x4[B]
```



<a name="InitMat4x4Diagonal"></a>
### func [InitMat4x4Diagonal](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L11>)

```go
func InitMat4x4Diagonal[T math.Number](x, y, z, w T) Mat4x4[T]
```



<a name="InitMat4x4Identity"></a>
### func [InitMat4x4Identity](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L19>)

```go
func InitMat4x4Identity[T math.Number]() Mat4x4[T]
```



<a name="InitMat4x4LookAt"></a>
### func [InitMat4x4LookAt](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L81>)

```go
func InitMat4x4LookAt[T math.Number](eye, center, up Vec3[T]) Mat4x4[T]
```



<a name="InitMat4x4Perspective"></a>
### func [InitMat4x4Perspective](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L63>)

```go
func InitMat4x4Perspective[T math.Number](fovy, width, height, near, far float64) Mat4x4[T]
```



<a name="InitMat4x4RotX"></a>
### func [InitMat4x4RotX](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L30>)

```go
func InitMat4x4RotX[T math.Number](theta T) Mat4x4[T]
```



<a name="InitMat4x4RotY"></a>
### func [InitMat4x4RotY](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L41>)

```go
func InitMat4x4RotY[T math.Number](theta T) Mat4x4[T]
```



<a name="InitMat4x4RotZ"></a>
### func [InitMat4x4RotZ](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L52>)

```go
func InitMat4x4RotZ[T math.Number](theta T) Mat4x4[T]
```



<a name="InitMat4x4Translation"></a>
### func [InitMat4x4Translation](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L22>)

```go
func InitMat4x4Translation[T math.Number](x, y, z T) Mat4x4[T]
```



<a name="Mat4x4[T].Add"></a>
### func \(Mat4x4\[T\]\) [Add](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L154>)

```go
func (a Mat4x4[T]) Add(b Mat4x4[T]) Mat4x4[T]
```



<a name="Mat4x4[T].Divscale"></a>
### func \(Mat4x4\[T\]\) [Divscale](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L126>)

```go
func (a Mat4x4[T]) Divscale(s T) Mat4x4[T]
```



<a name="Mat4x4[T].Get"></a>
### func \(Mat4x4\[T\]\) [Get](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L105>)

```go
func (a Mat4x4[T]) Get(row, col int) T
```



<a name="Mat4x4[T].HTMInverse"></a>
### func \(Mat4x4\[T\]\) [HTMInverse](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L174>)

```go
func (a Mat4x4[T]) HTMInverse() Mat4x4[T]
```



<a name="Mat4x4[T].Mul"></a>
### func \(Mat4x4\[T\]\) [Mul](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L137>)

```go
func (a Mat4x4[T]) Mul(b Mat4x4[T]) Mat4x4[T]
```



<a name="Mat4x4[T].MulVec3"></a>
### func \(Mat4x4\[T\]\) [MulVec3](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L195>)

```go
func (a Mat4x4[T]) MulVec3(v Vec3[T]) Vec3[T]
```



<a name="Mat4x4[T].Scale"></a>
### func \(Mat4x4\[T\]\) [Scale](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L116>)

```go
func (a Mat4x4[T]) Scale(s T) Mat4x4[T]
```



<a name="Mat4x4[T].ToArray"></a>
### func \(Mat4x4\[T\]\) [ToArray](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L109>)

```go
func (a Mat4x4[T]) ToArray() [16]T
```



<a name="Mat4x4[T].ToSlice"></a>
### func \(Mat4x4\[T\]\) [ToSlice](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L112>)

```go
func (a Mat4x4[T]) ToSlice() []T
```



<a name="Mat4x4[T].Transpose"></a>
### func \(Mat4x4\[T\]\) [Transpose](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L166>)

```go
func (a Mat4x4[T]) Transpose() Mat4x4[T]
```



<a name="Mat4x4[T].Write"></a>
### func \(\*Mat4x4\[T\]\) [Write](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/matrix4x4.go#L102>)

```go
func (a *Mat4x4[T]) Write(row, col int, value T)
```



<a name="Quat"></a>
## type [Quat](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L15-L17>)

Quat is a unit quaternion on a 4d hypersphere.

W is the real component. X Y and Z are the complex components i j and k.

It is also just a Vec4, with most of the utility functions of a vector.

```go
type Quat[T math.Number] struct {
    X, Y, Z, W T
}
```

<a name="CastQuat"></a>
### func [CastQuat](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L40>)

```go
func CastQuat[B, A math.Number](a Quat[A]) Quat[B]
```



<a name="InitQuat"></a>
### func [InitQuat](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L36>)

```go
func InitQuat[T math.Number](x, y, z, w T) Quat[T]
```



<a name="InitQuatAngleAxis"></a>
### func [InitQuatAngleAxis](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L26>)

```go
func InitQuatAngleAxis[T math.Number](angle, x, y, z T) Quat[T]
```

InitQuatAngleAxis creates a quaternion from an angle and an axis.

x y z \- have to be the elements of a unit vector.

<a name="InitQuatIdentity"></a>
### func [InitQuatIdentity](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L19>)

```go
func InitQuatIdentity[T math.Number]() Quat[T]
```



<a name="Quat[T].Abs"></a>
### func \(Quat\[T\]\) [Abs](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L189>)

```go
func (q Quat[T]) Abs() Quat[T]
```



<a name="Quat[T].Add"></a>
### func \(Quat\[T\]\) [Add](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L126>)

```go
func (q Quat[T]) Add(other Quat[T]) Quat[T]
```



<a name="Quat[T].Ceil"></a>
### func \(Quat\[T\]\) [Ceil](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L203>)

```go
func (q Quat[T]) Ceil() Quat[T]
```



<a name="Quat[T].Conjugate"></a>
### func \(Quat\[T\]\) [Conjugate](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L183>)

```go
func (q Quat[T]) Conjugate() Quat[T]
```



<a name="Quat[T].Distance"></a>
### func \(Quat\[T\]\) [Distance](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L152>)

```go
func (q Quat[T]) Distance(other Quat[T]) T
```



<a name="Quat[T].Divscale"></a>
### func \(Quat\[T\]\) [Divscale](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L88>)

```go
func (q Quat[T]) Divscale(s T) Quat[T]
```



<a name="Quat[T].Dot"></a>
### func \(Quat\[T\]\) [Dot](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L149>)

```go
func (q Quat[T]) Dot(o Quat[T]) T
```



<a name="Quat[T].Equals"></a>
### func \(Quat\[T\]\) [Equals](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L218>)

```go
func (q Quat[T]) Equals(other Quat[T]) bool
```



<a name="Quat[T].Floor"></a>
### func \(Quat\[T\]\) [Floor](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L196>)

```go
func (q Quat[T]) Floor() Quat[T]
```



<a name="Quat[T].InnerProduct"></a>
### func \(Quat\[T\]\) [InnerProduct](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L162>)

```go
func (q Quat[T]) InnerProduct() T
```



<a name="Quat[T].Length"></a>
### func \(Quat\[T\]\) [Length](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L165>)

```go
func (q Quat[T]) Length() T
```



<a name="Quat[T].Manhattan"></a>
### func \(Quat\[T\]\) [Manhattan](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L155>)

```go
func (q Quat[T]) Manhattan(other Quat[T]) T
```



<a name="Quat[T].Max"></a>
### func \(Quat\[T\]\) [Max](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L110>)

```go
func (q Quat[T]) Max(other Quat[T]) Quat[T]
```



<a name="Quat[T].Min"></a>
### func \(Quat\[T\]\) [Min](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L103>)

```go
func (q Quat[T]) Min(other Quat[T]) Quat[T]
```



<a name="Quat[T].Minmax"></a>
### func \(Quat\[T\]\) [Minmax](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L117>)

```go
func (q Quat[T]) Minmax(other ...Quat[T]) (min, max Quat[T])
```



<a name="Quat[T].Mul"></a>
### func \(Quat\[T\]\) [Mul](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L140>)

```go
func (q Quat[T]) Mul(o Quat[T]) Quat[T]
```



<a name="Quat[T].MulVec3"></a>
### func \(Quat\[T\]\) [MulVec3](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L265>)

```go
func (q Quat[T]) MulVec3(v Vec3[T]) Vec3[T]
```

MulVec3 is a passive rotation.

Active rotation is when the point is rotated with respect to the coordinate system, and passive rotation is when the coordinate system is rotated with respect to the point. The two rotations are opposite from each other.

```
func (q Quaternion[T]) MulVec(v Vector3) Vector3 {
	vQuat := Quaternion[T]{W: 0, X: v.X, Y: v.Y, Z: v.Z}
	res := q.MulQuat(vQuat).MulQuat(q.Conjugate())
	return Vector3{X: res.X, Y: res.Y, Z: res.Z}
}
```

<a name="Quat[T].Negate"></a>
### func \(Quat\[T\]\) [Negate](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L176>)

```go
func (q Quat[T]) Negate() Quat[T]
```



<a name="Quat[T].Normalize"></a>
### func \(Quat\[T\]\) [Normalize](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L158>)

```go
func (q Quat[T]) Normalize() Quat[T]
```



<a name="Quat[T].Offset"></a>
### func \(Quat\[T\]\) [Offset](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L95>)

```go
func (q Quat[T]) Offset(x, y, z, w T) Quat[T]
```



<a name="Quat[T].Round"></a>
### func \(Quat\[T\]\) [Round](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L210>)

```go
func (q Quat[T]) Round() Quat[T]
```



<a name="Quat[T].Scale"></a>
### func \(Quat\[T\]\) [Scale](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L81>)

```go
func (q Quat[T]) Scale(s T) Quat[T]
```



<a name="Quat[T].Set"></a>
### func \(Quat\[T\]\) [Set](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L65>)

```go
func (q Quat[T]) Set(x, y, z, w T) Quat[T]
```



<a name="Quat[T].SetW"></a>
### func \(Quat\[T\]\) [SetW](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L61>)

```go
func (q Quat[T]) SetW(w T) Quat[T]
```



<a name="Quat[T].SetX"></a>
### func \(Quat\[T\]\) [SetX](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L49>)

```go
func (q Quat[T]) SetX(x T) Quat[T]
```



<a name="Quat[T].SetY"></a>
### func \(Quat\[T\]\) [SetY](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L53>)

```go
func (q Quat[T]) SetY(y T) Quat[T]
```



<a name="Quat[T].SetZ"></a>
### func \(Quat\[T\]\) [SetZ](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L57>)

```go
func (q Quat[T]) SetZ(z T) Quat[T]
```



<a name="Quat[T].Sub"></a>
### func \(Quat\[T\]\) [Sub](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L133>)

```go
func (q Quat[T]) Sub(other Quat[T]) Quat[T]
```



<a name="Quat[T].Sum"></a>
### func \(Quat\[T\]\) [Sum](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L172>)

```go
func (q Quat[T]) Sum() T
```



<a name="Quat[T].ToArray"></a>
### func \(Quat\[T\]\) [ToArray](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L74>)

```go
func (q Quat[T]) ToArray() [4]T
```



<a name="Quat[T].ToMatrix"></a>
### func \(Quat\[T\]\) [ToMatrix](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L222>)

```go
func (q Quat[T]) ToMatrix() Mat4x4[T]
```



<a name="Quat[T].ToSlice"></a>
### func \(Quat\[T\]\) [ToSlice](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L77>)

```go
func (q Quat[T]) ToSlice() []T
```



<a name="Quat[T].Volume"></a>
### func \(Quat\[T\]\) [Volume](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/quaternion.go#L169>)

```go
func (q Quat[T]) Volume() T
```



<a name="Vec2"></a>
## type [Vec2](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L9-L11>)



```go
type Vec2[T math.Number] struct {
    X, Y T
}
```

<a name="CastVec2"></a>
### func [CastVec2](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L28>)

```go
func CastVec2[B, A math.Number](v Vec2[A]) Vec2[B]
```



<a name="InitVec2"></a>
### func [InitVec2](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L13>)

```go
func InitVec2[T math.Number](x, y T) Vec2[T]
```



<a name="InitVec2FromArray"></a>
### func [InitVec2FromArray](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L16>)

```go
func InitVec2FromArray[T math.Number](slice [2]T) Vec2[T]
```



<a name="InitVec2FromSlice"></a>
### func [InitVec2FromSlice](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L22>)

```go
func InitVec2FromSlice[T math.Number](slice []T) Vec2[T]
```



<a name="Vec2[T].Abs"></a>
### func \(Vec2\[T\]\) [Abs](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L135>)

```go
func (v Vec2[T]) Abs() Vec2[T]
```



<a name="Vec2[T].Add"></a>
### func \(Vec2\[T\]\) [Add](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L89>)

```go
func (v Vec2[T]) Add(other Vec2[T]) Vec2[T]
```



<a name="Vec2[T].Ceil"></a>
### func \(Vec2\[T\]\) [Ceil](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L145>)

```go
func (v Vec2[T]) Ceil() Vec2[T]
```



<a name="Vec2[T].Cross"></a>
### func \(Vec2\[T\]\) [Cross](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L100>)

```go
func (v Vec2[T]) Cross(other Vec2[T]) T
```



<a name="Vec2[T].Distance"></a>
### func \(Vec2\[T\]\) [Distance](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L106>)

```go
func (v Vec2[T]) Distance(other Vec2[T]) T
```



<a name="Vec2[T].Divscale"></a>
### func \(Vec2\[T\]\) [Divscale](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L59>)

```go
func (v Vec2[T]) Divscale(s T) Vec2[T]
```



<a name="Vec2[T].Dot"></a>
### func \(Vec2\[T\]\) [Dot](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L103>)

```go
func (v Vec2[T]) Dot(other Vec2[T]) T
```



<a name="Vec2[T].Equals"></a>
### func \(Vec2\[T\]\) [Equals](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L156>)

```go
func (v Vec2[T]) Equals(other Vec2[T]) bool
```



<a name="Vec2[T].Floor"></a>
### func \(Vec2\[T\]\) [Floor](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L140>)

```go
func (v Vec2[T]) Floor() Vec2[T]
```



<a name="Vec2[T].InnerProduct"></a>
### func \(Vec2\[T\]\) [InnerProduct](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L116>)

```go
func (v Vec2[T]) InnerProduct() T
```



<a name="Vec2[T].Length"></a>
### func \(Vec2\[T\]\) [Length](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L119>)

```go
func (v Vec2[T]) Length() T
```



<a name="Vec2[T].Manhattan"></a>
### func \(Vec2\[T\]\) [Manhattan](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L109>)

```go
func (v Vec2[T]) Manhattan(other Vec2[T]) T
```



<a name="Vec2[T].Max"></a>
### func \(Vec2\[T\]\) [Max](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L75>)

```go
func (v Vec2[T]) Max(other Vec2[T]) Vec2[T]
```



<a name="Vec2[T].Min"></a>
### func \(Vec2\[T\]\) [Min](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L70>)

```go
func (v Vec2[T]) Min(other Vec2[T]) Vec2[T]
```



<a name="Vec2[T].Minmax"></a>
### func \(Vec2\[T\]\) [Minmax](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L80>)

```go
func (v Vec2[T]) Minmax(other ...Vec2[T]) (min, max Vec2[T])
```



<a name="Vec2[T].Negate"></a>
### func \(Vec2\[T\]\) [Negate](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L130>)

```go
func (v Vec2[T]) Negate() Vec2[T]
```



<a name="Vec2[T].Normalize"></a>
### func \(Vec2\[T\]\) [Normalize](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L112>)

```go
func (v Vec2[T]) Normalize() Vec2[T]
```



<a name="Vec2[T].Offset"></a>
### func \(Vec2\[T\]\) [Offset](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L64>)

```go
func (v Vec2[T]) Offset(x, y, z T) Vec2[T]
```



<a name="Vec2[T].Round"></a>
### func \(Vec2\[T\]\) [Round](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L150>)

```go
func (v Vec2[T]) Round() Vec2[T]
```



<a name="Vec2[T].Scale"></a>
### func \(Vec2\[T\]\) [Scale](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L54>)

```go
func (v Vec2[T]) Scale(s T) Vec2[T]
```



<a name="Vec2[T].Set"></a>
### func \(Vec2\[T\]\) [Set](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L40>)

```go
func (v Vec2[T]) Set(x, y T) Vec2[T]
```



<a name="Vec2[T].SetX"></a>
### func \(Vec2\[T\]\) [SetX](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L32>)

```go
func (v Vec2[T]) SetX(x T) Vec2[T]
```



<a name="Vec2[T].SetY"></a>
### func \(Vec2\[T\]\) [SetY](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L36>)

```go
func (v Vec2[T]) SetY(y T) Vec2[T]
```



<a name="Vec2[T].Sub"></a>
### func \(Vec2\[T\]\) [Sub](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L94>)

```go
func (v Vec2[T]) Sub(other Vec2[T]) Vec2[T]
```



<a name="Vec2[T].Sum"></a>
### func \(Vec2\[T\]\) [Sum](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L126>)

```go
func (v Vec2[T]) Sum() T
```



<a name="Vec2[T].ToArray"></a>
### func \(Vec2\[T\]\) [ToArray](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L47>)

```go
func (v Vec2[T]) ToArray() [2]T
```



<a name="Vec2[T].ToSlice"></a>
### func \(Vec2\[T\]\) [ToSlice](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L50>)

```go
func (v Vec2[T]) ToSlice() []T
```



<a name="Vec2[T].Volume"></a>
### func \(Vec2\[T\]\) [Volume](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector2.go#L123>)

```go
func (v Vec2[T]) Volume() T
```



<a name="Vec3"></a>
## type [Vec3](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L9-L11>)



```go
type Vec3[T math.Number] struct {
    X, Y, Z T
}
```

<a name="CastVec3"></a>
### func [CastVec3](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L30>)

```go
func CastVec3[B, A math.Number](v Vec3[A]) Vec3[B]
```



<a name="InitVec3"></a>
### func [InitVec3](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L13>)

```go
func InitVec3[T math.Number](x, y, z T) Vec3[T]
```



<a name="InitVec3FromArray"></a>
### func [InitVec3FromArray](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L16>)

```go
func InitVec3FromArray[T math.Number](slice [3]T) Vec3[T]
```



<a name="InitVec3FromSlice"></a>
### func [InitVec3FromSlice](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L23>)

```go
func InitVec3FromSlice[T math.Number](slice []T) Vec3[T]
```



<a name="Vec3[T].Abs"></a>
### func \(Vec3\[T\]\) [Abs](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L154>)

```go
func (v Vec3[T]) Abs() Vec3[T]
```



<a name="Vec3[T].Add"></a>
### func \(Vec3\[T\]\) [Add](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L101>)

```go
func (v Vec3[T]) Add(other Vec3[T]) Vec3[T]
```



<a name="Vec3[T].Ceil"></a>
### func \(Vec3\[T\]\) [Ceil](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L166>)

```go
func (v Vec3[T]) Ceil() Vec3[T]
```



<a name="Vec3[T].Cross"></a>
### func \(Vec3\[T\]\) [Cross](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L114>)

```go
func (v Vec3[T]) Cross(other Vec3[T]) Vec3[T]
```



<a name="Vec3[T].Distance"></a>
### func \(Vec3\[T\]\) [Distance](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L124>)

```go
func (v Vec3[T]) Distance(other Vec3[T]) T
```



<a name="Vec3[T].Divscale"></a>
### func \(Vec3\[T\]\) [Divscale](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L67>)

```go
func (v Vec3[T]) Divscale(s T) Vec3[T]
```



<a name="Vec3[T].Dot"></a>
### func \(Vec3\[T\]\) [Dot](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L121>)

```go
func (v Vec3[T]) Dot(other Vec3[T]) T
```



<a name="Vec3[T].Equals"></a>
### func \(Vec3\[T\]\) [Equals](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L179>)

```go
func (v Vec3[T]) Equals(other Vec3[T]) bool
```



<a name="Vec3[T].Floor"></a>
### func \(Vec3\[T\]\) [Floor](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L160>)

```go
func (v Vec3[T]) Floor() Vec3[T]
```



<a name="Vec3[T].InnerProduct"></a>
### func \(Vec3\[T\]\) [InnerProduct](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L134>)

```go
func (v Vec3[T]) InnerProduct() T
```



<a name="Vec3[T].Length"></a>
### func \(Vec3\[T\]\) [Length](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L137>)

```go
func (v Vec3[T]) Length() T
```



<a name="Vec3[T].Manhattan"></a>
### func \(Vec3\[T\]\) [Manhattan](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L127>)

```go
func (v Vec3[T]) Manhattan(other Vec3[T]) T
```



<a name="Vec3[T].Max"></a>
### func \(Vec3\[T\]\) [Max](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L86>)

```go
func (v Vec3[T]) Max(other Vec3[T]) Vec3[T]
```



<a name="Vec3[T].Min"></a>
### func \(Vec3\[T\]\) [Min](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L80>)

```go
func (v Vec3[T]) Min(other Vec3[T]) Vec3[T]
```



<a name="Vec3[T].Minmax"></a>
### func \(Vec3\[T\]\) [Minmax](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L92>)

```go
func (v Vec3[T]) Minmax(other ...Vec3[T]) (min, max Vec3[T])
```



<a name="Vec3[T].Negate"></a>
### func \(Vec3\[T\]\) [Negate](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L148>)

```go
func (v Vec3[T]) Negate() Vec3[T]
```



<a name="Vec3[T].Normalize"></a>
### func \(Vec3\[T\]\) [Normalize](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L130>)

```go
func (v Vec3[T]) Normalize() Vec3[T]
```



<a name="Vec3[T].Offset"></a>
### func \(Vec3\[T\]\) [Offset](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L73>)

```go
func (v Vec3[T]) Offset(x, y, z T) Vec3[T]
```



<a name="Vec3[T].Round"></a>
### func \(Vec3\[T\]\) [Round](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L172>)

```go
func (v Vec3[T]) Round() Vec3[T]
```



<a name="Vec3[T].Scale"></a>
### func \(Vec3\[T\]\) [Scale](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L61>)

```go
func (v Vec3[T]) Scale(s T) Vec3[T]
```



<a name="Vec3[T].Set"></a>
### func \(Vec3\[T\]\) [Set](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L46>)

```go
func (v Vec3[T]) Set(x, y, z T) Vec3[T]
```



<a name="Vec3[T].SetX"></a>
### func \(Vec3\[T\]\) [SetX](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L34>)

```go
func (v Vec3[T]) SetX(x T) Vec3[T]
```



<a name="Vec3[T].SetY"></a>
### func \(Vec3\[T\]\) [SetY](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L38>)

```go
func (v Vec3[T]) SetY(y T) Vec3[T]
```



<a name="Vec3[T].SetZ"></a>
### func \(Vec3\[T\]\) [SetZ](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L42>)

```go
func (v Vec3[T]) SetZ(z T) Vec3[T]
```



<a name="Vec3[T].Sub"></a>
### func \(Vec3\[T\]\) [Sub](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L107>)

```go
func (v Vec3[T]) Sub(other Vec3[T]) Vec3[T]
```



<a name="Vec3[T].Sum"></a>
### func \(Vec3\[T\]\) [Sum](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L144>)

```go
func (v Vec3[T]) Sum() T
```



<a name="Vec3[T].ToArray"></a>
### func \(Vec3\[T\]\) [ToArray](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L54>)

```go
func (v Vec3[T]) ToArray() [3]T
```



<a name="Vec3[T].ToSlice"></a>
### func \(Vec3\[T\]\) [ToSlice](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L57>)

```go
func (v Vec3[T]) ToSlice() []T
```



<a name="Vec3[T].Volume"></a>
### func \(Vec3\[T\]\) [Volume](<https://github.com/StoneTrench/CovarexEngine/blob/master/engine/core/math/vector/vector3.go#L141>)

```go
func (v Vec3[T]) Volume() T
```

