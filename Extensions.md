
# Basic Data Types
## int
## double
## float

# Complex types
## Vector2
### VectorFromAngle
Given a angle in degrees, returns a direction vector pointing in that direction. This assumes that Vector2.Right is 0 radians
### VectorFromAngleRads
Given a angle in radians, returns a direction vector pointing in that direction. This assumes that Vector2.Right is 0 radians
### AngleFromVector
Given a direction vector get the angle in degrees. This assumes that Vector2.Right is 0 degrees
### AngleFromVectorRads
Given a direction vector get the angle in radians. This assumes that Vector2.Right is 0 radians

### PerpendicularClockwise
Gets a vector that's rotated 90 degrees clockwise.
### PerpendicularCounterClockwise
Gets a vector that's rotated 90 degrees counter clockwise.

### AngleTo
Given 2 angles, gets the difference in angle between them

For example if you give it (1, 1) and (1, 0) it would return 45 degrees.

### FindScaleFactor
Given a size, and a targetSize, finds the scale factor needed to fit the size into the target size, Including fractional proportions when the size would need to be decreased to fit the size

For example if I have a size of (2, 2) and a target of (16, 9), it would return a scale factor of (4.5, 4.5) as `(2 * 4.5, 2 * 4.5)` would be (9, 9) and is the smallest that would fit inside (16, 9). 

If the `stretchToFit` option is enabled, this will return a non uniform scale. For example finding the scale factor of (2, 2) to (16, 9) would in this case be (8, 4.5) as multiplying `(2 * 8, 2 * 4.5)` would give you the target scale of (16, 9). 

### Floor/Ciel/Round
There are several functions that do floor/ciel/round for both Vector2 and also converting to Vector2Int they do what it says on the tin
### Clamp
Clamps the Vector2 from Vector2Int min to Vector2int max

For example (-4, 6) clamped to min (0,0) max (5, 5) would return (0, 5) 



## Vector2Int
### Clamp
Clamps the Vector2 from Vector2Int min to Vector2int max

For example (-4, 6) clamped to min (0,0) max (5, 5) would return (0, 5) 

### GetCoordinateFromIndex
The inverse of GetIndexFromCoordinate, given a size, and an index, gets a coordinate inside a grid of that size.

Used to turn 1D arrays into 2D arrays. 

For example in a 3x3 grid, index 5 belongs to (1, 1)
7,8,9
4,5,6
1,2,3

### GetIndexFromCoordinate
The inverse of GetCoordinateFromIndex, given a size, and a position inside that size, gets a unique index.

Used to turn 2D arrays into 1D arrays

For example in a 3x3 grid, position (1, 0) is index 4
7,8,9
4,5,6
1,2,3
## Vector3
## Vector4

# Collections
## Array
## Enumerable
## List

# Unity Specific
## Color