# Point
```go
type point struct{
  lat : float
  lon : float
}

// Valid check if point can exist in real world!
// For example :
// if -90<lat<+90 it's OK else raise an error
// if -180<lon<+180 it's OK else raise an error
func (p point) Valid() (error){
  ...
}
```

# Polygon
```go
type polygon struct{
  polygons : []polygonElement
}

type polygonElement struct{
  points : map[int]point
  in     : bool
}
```