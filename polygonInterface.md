[First Idea](#first_idea)

[With Orb](#use-orb)

***

# [First Idea](#first_idea)

## Point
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

## Polygon
```go
// Polygon contains all sub-polygons
// it should contain at least 1 polygonElement with in=true
type polygon struct{
  polygons : []*polygonElement
}

// polygonElement is a simple polygon.
// It contains points (at least 4 since first and last have to be identicals)
// if `in` is true, there is a positive polygon, else it's a negative.
type polygonElement struct{
  points : map[int]*point
  in     : bool
}

func (p polygonElement) GetBBox() (float, float, float, float){
  minLat := float(90)
  maxLat := float(-90)
  minLon := float(180)
  maxLon := float(-180)
  for _, v := range p.point{
    if v.lat < minLat {
       minLat = v.lat
    }
    if v.lat > maxLat {
       maxLat = v.lat
    }
    if v.lon < minLon {
       minLon = v.lon
    }
    if v.lon > maxLon {
       maxLon = v.lon
    }
  } 
  return minLon,minLat,maxLon,maxLat
}

```

***
# [Use Orb](#use-orb)

Using Polygon from github.com/paulmach/orb seems to be an another good idea...
Well tested and managed.
I must add some features but it could be ok :smile: